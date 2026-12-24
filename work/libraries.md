# Libraries to study

The lead runs `reference-reader` once per row, with the library name in the prompt.
To add a library, add a row.

| Library | Language | Output | Start from | Focus |
| --- | --- | --- | --- | --- |
| log4j2 | Java | work/research/log4j2.md | logging.apache.org/log4j/2.x | Async loggers, garbage-free mode, JSON template layout, lookups (Log4Shell) |
| slf4j | Java | work/research/slf4j.md | slf4j.org | Provider discovery in 2.x, fluent API key-value pairs, MDC, markers |
| logback | Java | work/research/logback.md | logback.qos.ch | Appender and encoder pipeline, AsyncAppender queue and drop rules, OTel Logback appender |
| spring-boot-logging | Java | work/research/spring-boot-logging.md | docs.spring.io/spring-boot | LoggingSystem, logging.* properties, structured logging, trace IDs, what a starter needs |
| pino | Node | work/research/pino.md | getpino.io | Serialization, sonic-boom, worker-thread transports, child loggers, redaction |
| winston | Node | work/research/winston.md | github.com/winstonjs/winston | Formats pipeline, transports, exception handling, why it is slower than pino |
| python-logging | Python | work/research/python-logging.md | docs.python.org/3/library/logging.html | Handlers, LogRecord, QueueHandler, locking, OTel handler |
| structlog | Python | work/research/structlog.md | structlog.org | Processor chain, contextvars, bound loggers, performance guide |
| loguru | Python | work/research/loguru.md | loguru.readthedocs.io | Sinks, enqueue mode, bind and contextualize, exception formatting |
| slog | Go | work/research/slog.md | pkg.go.dev/log/slog | Handler interface, Enabled check, Attr and LogValuer, allocations |
| zap | Go | work/research/zap.md | pkg.go.dev/go.uber.org/zap | Core interface, typed fields, encoder pools, sampling |
| zerolog | Go | work/research/zerolog.md | github.com/rs/zerolog | Chained events, zero-allocation encoding, context, sampling |

`ref-otel` is separate: it writes work/research/otel.md, the rules Argus must follow.
