---
title: OtelDisGo
weight: 6
description: OpenTelemetry tracing and metrics middleware for the disgo handler router.
---

[`github.com/disgoorg/oteldisgo`](https://github.com/disgoorg/oteldisgo) is a [`disgo/handler`](/docs/disgo/handler) middleware that
records an [OpenTelemetry](https://opentelemetry.io/) span and a set of metrics for every interaction your router handles:
slash commands, user/message commands, autocomplete, components and modals.

```sh
go get github.com/disgoorg/oteldisgo
```

Go reference: [pkg.go.dev/github.com/disgoorg/oteldisgo](https://pkg.go.dev/github.com/disgoorg/oteldisgo)

{{< callout type="info" >}}
**Compatibility:** oteldisgo has no tagged releases; `@latest` resolves to the newest commit
(`v0.0.0-20261027235519-d7e7d83e9ed0` at the time of writing). It requires **Go 1.26** (with `GOTOOLCHAIN=auto` the go
command downloads it for you) and OpenTelemetry v1.47. Its `go.mod` asks for DisGo v0.19.6, but it **compiles with DisGo v0.20.0**,
and the example below was built against v0.20.0.
{{< /callout >}}

## Setup

Add the middleware to your router with `Use`. The argument is a server name. It's stored but currently not added to the spans.

```go
r := handler.New()
r.Use(oteldisgo.Middleware("my-bot"))
r.Command("/ping", handlePing)
```

The middleware uses the global `otel.GetTracerProvider()` and `otel.GetMeterProvider()` unless you pass your own. Without an SDK
configured, both are no-ops, so you also need to set up providers and exporters.

## Full example with stdout exporters

This bot prints every span and, every 30 seconds, the metrics to stdout. That's handy for trying things out before you
point it at Jaeger, Tempo, Honeycomb or an OTLP collector.

```go {filename="main.go"}
package main

import (
	"context"
	"errors"
	"log/slog"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/disgoorg/disgo"
	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/snowflake/v2"
	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/exporters/stdout/stdoutmetric"
	"go.opentelemetry.io/otel/exporters/stdout/stdouttrace"
	sdkmetric "go.opentelemetry.io/otel/sdk/metric"
	"go.opentelemetry.io/otel/sdk/resource"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	semconv "go.opentelemetry.io/otel/semconv/v1.26.0"
	"go.opentelemetry.io/otel/trace"

	"github.com/disgoorg/oteldisgo"
)

var (
	token   = os.Getenv("DISCORD_BOT_TOKEN")
	guildID = snowflake.GetEnv("DISCORD_GUILD_ID")

	commands = []discord.ApplicationCommandCreate{
		discord.SlashCommandCreate{Name: "ping", Description: "Replies with pong"},
	}
)

var tracer = otel.Tracer("my-bot")

func main() {
	shutdown, err := setupOTel()
	if err != nil {
		slog.Error("failed to set up OpenTelemetry", slog.Any("err", err))
		return
	}
	defer func() {
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()
		_ = shutdown(ctx) // flushes the remaining spans and metrics
	}()

	r := handler.New()
	r.Use(oteldisgo.Middleware("my-bot"))
	r.Command("/ping", handlePing)

	client, err := disgo.New(token,
		bot.WithDefaultGateway(),
		bot.WithEventListeners(r),
	)
	if err != nil {
		slog.Error("error while building disgo", slog.Any("err", err))
		return
	}
	defer client.Close(context.TODO())

	if err = handler.SyncCommands(client, commands, []snowflake.ID{guildID}); err != nil {
		slog.Error("error while syncing commands", slog.Any("err", err))
	}

	if err = client.OpenGateway(context.TODO()); err != nil {
		slog.Error("error while opening gateway", slog.Any("err", err))
		return
	}

	s := make(chan os.Signal, 1)
	signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
	<-s
}

func handlePing(e *handler.CommandEvent) error {
	// e.Ctx carries the span oteldisgo started, so this becomes a child span
	_, span := tracer.Start(e.Ctx, "build-response", trace.WithAttributes(attribute.String("my.attribute", "test")))
	content := "pong"
	span.End()

	return e.CreateMessage(discord.MessageCreate{Content: content})
}

func setupOTel() (func(context.Context) error, error) {
	res := resource.NewWithAttributes(semconv.SchemaURL, semconv.ServiceName("my-bot"))

	traceExporter, err := stdouttrace.New(stdouttrace.WithPrettyPrint())
	if err != nil {
		return nil, err
	}
	tp := sdktrace.NewTracerProvider(
		sdktrace.WithBatcher(traceExporter),
		sdktrace.WithResource(res),
	)
	otel.SetTracerProvider(tp)

	metricExporter, err := stdoutmetric.New()
	if err != nil {
		return nil, err
	}
	mp := sdkmetric.NewMeterProvider(
		sdkmetric.WithReader(sdkmetric.NewPeriodicReader(metricExporter, sdkmetric.WithInterval(30*time.Second))),
		sdkmetric.WithResource(res),
	)
	otel.SetMeterProvider(mp)

	return func(ctx context.Context) error {
		return errors.Join(tp.Shutdown(ctx), mp.Shutdown(ctx))
	}, nil
}
```

```sh
go get github.com/disgoorg/disgo@v0.20.0 github.com/disgoorg/oteldisgo@latest \
	go.opentelemetry.io/otel/exporters/stdout/stdouttrace go.opentelemetry.io/otel/exporters/stdout/stdoutmetric
```

For production, swap `stdouttrace` for `otlptracehttp` / `otlptracegrpc`. The
[oteldisgo `_example`](https://github.com/disgoorg/oteldisgo/tree/master/_example) shows an OTLP HTTP setup.

## Tracing REST calls too

The middleware puts the interaction span into `e.Ctx`. `disgo/handler` already passes `e.Ctx` to interaction responses
(`e.CreateMessage`, `e.DeferCreateMessage`, ...). If you give the REST client an instrumented HTTP transport, those HTTP
requests show up as child spans automatically:

```go
client, err := disgo.New(token,
	bot.WithDefaultGateway(),
	bot.WithRestClientConfigOpts(
		rest.WithHTTPClient(&http.Client{
			Transport: otelhttp.NewTransport(nil), // go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp
			Timeout:   5 * time.Second,
		}),
	),
	bot.WithEventListeners(r),
)
```

For other REST calls inside a handler, pass the context yourself: `e.Client().Rest.GetMember(guildID, userID, rest.WithCtx(e.Ctx))`.

## Options

```go
r.Use(oteldisgo.Middleware("my-bot",
	oteldisgo.WithTracerProvider(tp),   // default: otel.GetTracerProvider()
	oteldisgo.WithMeterProvider(mp),    // default: otel.GetMeterProvider()
	// return false to skip instrumentation for an interaction
	oteldisgo.WithFilter(func(e *handler.InteractionEvent) bool {
		return e.Type() != discord.InteractionTypeAutocomplete
	}),
	// customise span names (also used as the interaction.name metric attribute)
	oteldisgo.WithSpanNameFormatter(func(e *handler.InteractionEvent) string {
		if i, ok := e.Interaction.(discord.ApplicationCommandInteraction); ok {
			return "cmd " + i.Data.CommandName()
		}
		return "interaction"
	}),
))
```

## What gets recorded

### Spans

One span of kind `SERVER` per interaction. By default it's named after the interaction type and its route:

| Interaction | Span name |
|---|---|
| Slash command | `SlashCommand: /settings/language` |
| User / message / entry point command | `UserCommand: /Info`, `MessageCommand: /Report`, `EntryPointCommand: /launch` |
| Autocomplete | `Autocomplete: /play` |
| Button / select menu | `Button: /ticket/{id}/close`, `SelectMenu: /role-picker` |
| Modal | `ModalSubmit: /feedback` |

Route variables are replaced with their `{name}` placeholders after the handler has run. So `/ticket/123/close` routed by
`/ticket/{id}/close` becomes `Button: /ticket/{id}/close`, which keeps span names low-cardinality. If the handler returns an
error, the span records it and gets status `Error`.

Attributes on every span:

| Attribute | Value |
|---|---|
| `interaction.type` | Interaction type as int (2 = command, 3 = component, 4 = autocomplete, 5 = modal) |
| `interaction.id`, `interaction.application.id`, `interaction.user.id` | IDs as strings |
| `interaction.channel.id` | Channel ID (when available) |
| `interaction.guild.id` | Guild ID (not set in DMs) |
| `interaction.createdat` | Creation time of the interaction |

Extra attributes by type:

| Type | Attributes |
|---|---|
| Application commands | `interaction.command.id`, `interaction.command.name`, `interaction.command.guild.id` (guild commands) |
| Slash commands, autocomplete | `interaction.command.path`, `interaction.command.subcommand`, `interaction.command.subcommandgroup` |
| User command | `interaction.command.user.id` |
| Message command | `interaction.command.message.id` |
| Components | `interaction.component.type`, `interaction.component.customid` |
| Modals | `interaction.modal.customid` |

### Metrics

| Instrument | Type | Unit | Attributes |
|---|---|---|---|
| `discord.interaction.duration` | Float64Histogram | `s` | `interaction.type`, `interaction.name`, `interaction.status` (`ok`/`error`) |
| `discord.interaction.count` | Int64Counter | `{interaction}` | same as above |
| `discord.interaction.active` | Int64UpDownCounter | `{interaction}` | `interaction.type` |

`interaction.name` is the span name, so a custom `WithSpanNameFormatter` affects your metric cardinality too. Keep user IDs
and other unbounded values out of it.

The tracer and meter are registered under the instrumentation name `github.com/disgoorg/disgo` with DisGo's version.

## See also

- [Handler](/docs/disgo/handler): routing and middlewares
- [OpenTelemetry Go getting started](https://opentelemetry.io/docs/languages/go/getting-started/)
