(chp-crossterm)=
# crossterm crate

The [crossterm](https://crates.io/crates/crossterm) crate is a *cross-platform
terminal manipulation library* for Rust.
It provides a *simple, efficient, and safe* way to interact with terminals,
enabling developers to create
[TUIs](https://en.wikipedia.org/wiki/Text-based_user_interface) (Text-based
User Interfaces), including *text-based games*.

`crossterm` is *platform-agnostic*.
It works seamlessly on [Windows](https://en.wikipedia.org/wiki/Microsoft_Windows),
[Linux](https://en.wikipedia.org/wiki/Linux), and
[macOS](https://en.wikipedia.org/wiki/MacOS).
It achieves this by abstracting over system APIs (such as *WinAPI* on
Windows and *ANSI escape codes* on Unix-like systems).

## Raw Mode

*Raw mode* allows fine-grained control over terminal input (e.g., disabling
line buffering for real-time keypress detection).

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use crossterm::terminal::{disable_raw_mode, enable_raw_mode};

// Enter raw mode
enable_raw_mode()?;

// Exit raw mode when done
disable_raw_mode()?;
```

## Alternate Screen Buffer

Many terminal applications (e.g., text editors, TUIs) use an *alternate
screen buffer* to avoid scrolling artifacts.

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use crossterm::execute;
use crossterm::terminal::{EnterAlternateScreen, LeaveAlternateScreen};
use std::io::stdout;

let mut stdout = stdout();

// Switch to alternate screen
execute!(stdout, EnterAlternateScreen)?;

// Return to the main screen
execute!(stdout, LeaveAlternateScreen)?;
```

## Cursor Manipulation

We can move the cursor, change its visibility, or even hide it.

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use crossterm::cursor::{MoveTo, SetCursorStyle};
use crossterm::execute;
use std::io::stdout;

let mut stdout = stdout();

// Move cursor to (x=5, y=10)
execute!(stdout, MoveTo(5, 10))?;

// Make the cursor blink
execute!(stdout, SetCursorStyle::BlinkingBlock)?;

// Set the cursor as a steady bar
execute!(stdout, SetCursorStyle::SteadyBar)?;

// Reset the cursor to default
execute!(stdout, SetCursorStyle::DefaultUserShape)?;
```

## Styling Text

`crossterm` supports *colors* (16, 256, or RGB) and *text
attributes* (bold, italic, etc.).

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use crossterm::execute;
use crossterm::style::{Color, Print, PrintStyledContent, SetForegroundColor,
  Stylize};
use std::io::stdout;

let mut stdout = stdout();

// Print colored text
execute!(
  stdout,
  SetForegroundColor(Color::Red),
  Print("This is a red text.\n"),
)?;

// Using the `Stylize` trait (more ergonomic)
let styled_text = "This is important!".bold().red().on_white();
execute!(stdout, PrintStyledContent(styled_text))?;
```

## Reading Events

The `read()` function waits for a user input, and returns the corresponding
`Event` object.

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use crossterm::event::{read, Event, KeyCode, KeyEventKind};
use crossterm::terminal::{disable_raw_mode, enable_raw_mode};

fn main() -> std::io::Result<()> {

  enable_raw_mode()?;

  println!("Press 'q' to quit...");

  loop {
    if let Ok(event) = read() { // Block until event
      match event {
        Event::Key(key) => {
          if key.code == KeyCode::Char('q') && key.kind == KeyEventKind::Press {
            break;
          }
        }
        Event::Resize(width, height) => {
          println!("Terminal resized to {}x{}", width, height);
        }
        _ => {}
      }
    }
  }

  disable_raw_mode()?;
  Ok(())
}
```

## Non-Blocking reading

By default, `read()` is *blocking* (waits for input). For
*non-blocking* mode, we use first the `poll()` function:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use crossterm::event::{poll, read, Event, KeyCode, KeyEventKind};
use crossterm::terminal::{disable_raw_mode, enable_raw_mode};
use std::time::Duration;

fn main() -> std::io::Result<()> {

  enable_raw_mode()?;

  loop {
    if poll(Duration::from_millis(100))? {
      let event = read()?;
      if let Event::Key(key) = event {
        if key.code == KeyCode::Char('q') {
          break;
        }
      }
    }
    // Do other work here
  }

  disable_raw_mode()?;
  Ok(())
}
```

## Menu Example

We present here an example of how to build a simple menu, where elements are
selected using the UP and DOWN arrow keys and ENTER.

First we import the needed objects:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use crossterm::execute;
use crossterm::terminal::{Clear, ClearType, disable_raw_mode, enable_raw_mode};
use crossterm::cursor::MoveTo;
use crossterm::style::{Print, SetForegroundColor};
use crossterm::event::{read, Event, KeyCode};
use std::io::stdout;
```

We create a `Menu` enum that will define the menu entries, plus a `Null`
entry for representing an absence of choice:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

#[derive(Debug, Copy, Clone)]
enum Menu {
  Play,
  Highscores,
  Settings,
  Quit,
  Null,
}
```

The following array contains the list of menu items to display:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

const OPTIONS: [Menu;4] = [Menu::Play, Menu::Highscores, Menu::Settings,
  Menu::Quit];
const N: usize = OPTIONS.len();
```

The following function prints the menu on screen, using a different color for
the current user selection:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

fn draw_menu(stdout: &mut std::io::Stdout, sel: usize) -> std::io::Result<()> {

  for (i, option) in OPTIONS.iter().enumerate() {
    let (cursor, color) =
      if i == sel { ('>', crossterm::style::Color::Green) }
      else { (' ', crossterm::style::Color::White) };
    execute!(
      stdout,
      SetForegroundColor(color),
      MoveTo(0, i as u16),
      Print(format!("{} {:?} ", cursor, option)),
    )?;
  }

  Ok(())
}
```

Here is an event processing function that processes only one key event:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

fn process_event(sel: &mut usize) -> std::io::Result<Menu> {

  let mut choice = Menu::Null;

  if let Ok(event) = read() {
    match event {
      Event::Key(key) => {
        match key.code {
          KeyCode::Up => *sel = (*sel + N - 1) % N,
          KeyCode::Down => *sel = (*sel + 1) % N,
          KeyCode::Enter => choice = OPTIONS[*sel],
          _ => {} // Ignore other keys
        }
      }
      _ => {} // Ignore other events
    }
  }

  Ok(choice)
}
```

The main function initializes the *raw mode* and the *alternate
screen*, then run the main loop in which we:

1. Clear the screen.
2. Draw the menu.
3. Process one event.
4. Process the user's selection, if any.

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

fn main() -> std::io::Result<()> {

  // Enable raw mode & enter alternate screen
  enable_raw_mode()?;
  let mut stdout = stdout();
  execute!(stdout, crossterm::terminal::EnterAlternateScreen)?;

  // current menu selection
  let mut sel: usize = 0;

  // Main loop
  loop {
    // Clear screen
    execute!(stdout, Clear(ClearType::All))?;

    // Draw
    draw_menu(&mut stdout, sel)?;

    // Events
    let choice = process_event(&mut sel)?;

    // Process choice
    match choice {
      Menu::Quit => break,
      Menu::Null => (),
      _ => {
        // Print selection
        execute!(stdout, Clear(ClearType::All), MoveTo(0, 0),
          Print(format!("Selected: {:?}", choice)),
        )?;
        std::thread::sleep(std::time::Duration::from_secs(1));
      }
    }
  }

  // Leave alternate screen & disable raw mode
  execute!(stdout, crossterm::terminal::LeaveAlternateScreen)?;
  disable_raw_mode()?;

  Ok(())
}
```

## Terminal Size and Layout

We can query the terminal size, in order, for instance, to adjust the layout
dynamically.

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use crossterm::terminal::size;

if let Ok((width, height)) = size() {
  println!("Terminal size: {}x{}", width, height);
}
```
