# Changelog

## printify 1.0.4

#### Fixed

- [`print_step()`](https://s3rdia.github.io/printify/reference/messages.md):
  Multi line messages are now reduced to one liners to make sure they
  won’t be displayed twice. (21.12.2026)

#### Optimization

- Plain text messages without bracket placeholders now skip the
  formatting/substitution work, message token handling no longer
  recomputes the call stack, and suppression checks are lighter. This
  reduces overhead and memory allocation when many messages are
  produced. (21.12.2026)

#### Additionally

- `README`, `DESCRIPTION`: Removed `DeepWiki` link because it caused
  false positives in CRAN checks lately. (21.12.2026)

## printify 1.0.3

CRAN release: 2026-07-14

#### Fixed

- [`print_start_message()`](https://s3rdia.github.io/printify/reference/messages.md):
  Now doesn’t reset start timer anymore when message is suppressed.
  (04.07.2026)

#### Optimization

- I underestimated how big in size the call stack can get depending on
  what functions are called. Therefore the message stack now doesn’t
  receive the full call stack per message anymore but a condensed
  version and just as a list of character strings. (04.07.2026)

## printify 1.0.2

CRAN release: 2026-06-17

#### Fixed

- [`print_step()`](https://s3rdia.github.io/printify/reference/messages.md):
  Doesn’t print empty lines anymore, when surrounding the function with
  [`suppressMessages()`](https://rdrr.io/r/base/message.html).
  (01.06.2026)

#### Optimization

- [`print_step()`](https://s3rdia.github.io/printify/reference/messages.md),
  [`print_start_message()`](https://s3rdia.github.io/printify/reference/messages.md),
  [`print_headline()`](https://s3rdia.github.io/printify/reference/messages.md),
  [`print_closing()`](https://s3rdia.github.io/printify/reference/messages.md):
  Execution token is now only retrieved, if the print function is called
  from a low depth. Meaning deeply nested print statements wont retrieve
  the token because this becomes very resource heavy. (13.06.2026)

## printify 1.0.1

CRAN release: 2026-05-16

#### New functionality

- [`set_no_color()`](https://s3rdia.github.io/printify/reference/message_helpers.md):
  Suppresses the color codes so that messages can be printed clean. The
  option is auto controlled on load via the system variable `NO_COLOR`
  but can also be set individually by this function. Console output in
  e.g. RStudio vs. output to a logging system should be handled
  automatically rightnow. (25.04.2026, thanks to
  [@TroyHernandez](https://github.com/TroyHernandez))
- [`set_up_custom_message()`](https://s3rdia.github.io/printify/reference/messages.md):
  Waiting symbols as well as the color of the time stamps can now be
  customized. (25.04.2026)
- [`print_step()`](https://s3rdia.github.io/printify/reference/messages.md):
  Now has a new `in_place` parameter, which prints the message on the
  same line as before, instead of in the next line. This can e.g. be
  used inside loops as follows. (29.04.2026)

&nbsp;

    new_in_place_steps <- function(){
        print_start_message()

        print_step("MAJOR", "Let's get started...")

        for (i in seq_len(10)){
            print_step("Minor", "This is in place step [i] of 10", i = i, in_place = TRUE)
            Sys.sleep(0.25)
        }

        print_step("MAJOR", "Loop has ended")

        print_closing()
    }


    new_in_place_steps()

#### Changed functionality

- [`set_up_custom_message()`](https://s3rdia.github.io/printify/reference/messages.md):
  The way custom messages are set up has slightly changed and will break
  existing code. Custom message types are now stored globally and are
  called within quotation marks like all the other built-in message
  types. See updated README for the new handling. (25.04.2026)

#### Fixed

- [`print_step()`](https://s3rdia.github.io/printify/reference/messages.md):
  Waiting character “?” is now drawn as intended in non-utf8 mode.
  (25.04.2026)

#### Additionally

- Message time stamps are now drawn in a lighter grey to enhance
  visibility on darker themes. (20.04.2026)

## printify 1.0.0

CRAN release: 2026-04-21

- Initial CRAN submission.
