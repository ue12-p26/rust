(chp-ratatui)=
# ratatui crate

`ratatui` is a library for building terminal user interfaces
([TUIs](https://en.wikipedia.org/wiki/Text-based_user_interface)):
interactive programs that run inside a terminal.

`ratatui` provides only drawing functionalities.
By default it relies on a second library, [crossterm](#chp-crossterm), to
talk to the terminal and read the keyboard.

## Minimal program

Here is a very simple working `ratatui` program that draws a single
widget (similar to a [Graphical
Widget](https://en.wikipedia.org/wiki/Graphical_widget)), here a simple
*text box*.

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use ratatui::crossterm::event;

fn main() -> std::io::Result<()> {

  // Run TUI app
  ratatui::run(|terminal| {
    loop {

      // Draw text
      terminal.draw(|frame| {
        frame.render_widget("Hello, Ratatui! Press any key to quit.",
                            frame.area());
      })?;

      // Process event
      if event::read()?.is_key_press() {
        break Ok(());
      }
    }
  })
}
```

## Immediate mode

In `ratatui` we describe the whole screen again on every frame. There is no
button or label object that stays alive and that we modify later. This style is
called *immediate-mode rendering*.

:::{note} Retained mode
Many graphical toolkits use *retained mode* instead: we create a label
once, then call something like `label.set_text(...)`.
In Ratatui we change our own data, and the next frame is built from it. The
screen cannot drift out of step with the data, as long as we redraw after
each change.
:::

Redrawing everything sounds wasteful, but little of it reaches the terminal.
Widgets write into a *buffer*, an in-memory grid with one cell per
character position. Each cell holds a symbol and its style. `ratatui`
compares the new buffer with the previous one and sends only the cells that
changed.

## Layout

`ratatui` offers a [Layout manager](https://en.wikipedia.org/wiki/Layout_manager)
to dispose widgets automatically onto a grid.
We just have to define *layout directions* (see the table below for a small
list of [ratatui layouts](https://ratatui.rs/examples/layout)), and
constraints on the different widgets, setting some widths or heights, some
relative positions, and the layout manager will
compute all the other missing sizes and positions in order to layout the widget
on the whole terminal space, loosing no space. A list of the different available
constraints is shown below.

When the terminal is too small to satisfy every constraint, `ratatui` gets
as close as it can.

:::{list-table} Ratatui layout constraints
:name: tab-ratatui-constraints
:header-rows: 1
:align: center

* - Constraint
  - Meaning
* - `Length(n)`
  - Exactly `n` cells.
* - `Percentage(p)`
  - `p` percent of the available space.
* - `Ratio(a, b)`
  - The fraction `a/b` of the space.
* - `Min(n)`
  - At least `n` cells.
* - `Max(n)`
  - At most `n` cells.
* - `Fill(w)`
  - A share of the leftover space, weighted by `w`.
:::

:::{list-table} Ratatui layout types
:name: tab-ratatui-layouts
:header-rows: 1
:align: center

* - Layout
  - Meaning
* - `Layout::vertical(a)`
  - Organize vertically, from top to bottom, the widgets contained inside the
    array `a`. Widgets use all the horizontal space available.
* - `Layout::horizontal(a)`
  - Organize horizontally, from left to right, the widgets contained inside
    the array `a`. Widgets use all the vertical space available.
:::

Let us see an example.
First we import the needed objects from the library:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use ratatui::Frame;
use ratatui::layout::{Constraint, Layout};
use ratatui::widgets::Block;
```

The following `draw()` function is responsible for drawing our TUI.

We start by defining a *vertical* layout that uses the whole space of the
frame area, and in which we put three *widgets* from top to bottom. Each
widget uses all the available horizontal space:
- We set the first widget, called *header*, to use three lines
  exactly.
- The second widget, *body*, is set to fill all the vertical space
  that will be left.
- The last width, *footer*, uses exactly one line at the bottom.

Inside the *body* widget, we define an *horizontal* layout in which we
put two widgets:
- First a widget called *sidebar* that uses 30% of the horizontal
  space.
- Then a widget called *main* that uses the left space.

We then create the three widgets *header*, *sidebar* and *main*
to be framed widgets with a title.

Finally, the *footer* widget is defined to be just a line of text:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

fn draw(frame: &mut Frame) {
  let [header, body, footer] = Layout::vertical([
    Constraint::Length(3),
    Constraint::Fill(1),
    Constraint::Length(1),
  ]).areas(frame.area());

  let [sidebar, main] =
    Layout::horizontal([Constraint::Percentage(30),
                        Constraint::Fill(1)]).areas(body);

  frame.render_widget(Block::bordered().title("Header"), header);
  frame.render_widget(Block::bordered().title("Sidebar"), sidebar);
  frame.render_widget(Block::bordered().title("Main"), main);

  frame.render_widget("Press any key to quit", footer);
}
```

Here is the main function that runs the loop and draw the TUI:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use ratatui::crossterm::event;

fn main() -> std::io::Result<()> {

  // Run TUI app
  ratatui::run(|terminal| {
    loop {

      // Draw text
      terminal.draw(draw)?;

      // Process event
      if event::read()?.is_key_press() {
        break Ok(());
      }
    }
  })
}
```

## Widgets

A widget is an object that knows how to draw itself into a rectangle of the
buffer. See the table below for a small list of [ratatui
widgets](https://ratatui.rs/examples/widgets).

:::{list-table} Ratatui widgets
:name: tab-ratatui-widgets
:header-rows: 1
:align: center

* - Widget
  - Description
* - `Block`
  - A framed zone with a title.
* - `Paragraph`
  - A text zone, with optional wrapping and scrolling.
* - `List`
  - A vertical list of selectable items.
* - `Table`
  - A table, with rows and columns.
* - `Tabs`
  - A component that present tab views and allow to switch between
    them.
* - `Gauge`
  - A progress bar.
* - `BarChart`
  - Draw a bar graph (histogram).
* - `Chart`
  - Draw a 2D plot from points.
* - *string*
  - A *string* object (`&str`) can be used in place of a
    *widget* object inside the `render_widget()` method.
:::

## Text

In `ratatui`, a text is decomposed in *three levels*:
1. A `Span` is a run of characters with *one style*.
2. A `Line` is a sequence of spans.
3. A `Text` is a sequence of lines.

## Style

A `Style` sets foreground colour, background colour and modifiers such as
bold.
The `Stylize` trait adds shortcuts, so we can write expression like
`"warning".yellow().bold()`.

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use ratatui::Frame;
use ratatui::style::{Color, Style, Stylize};
use ratatui::text::{Line, Span};
use ratatui::widgets::{Block, Paragraph, Wrap};
```

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

fn draw(frame: &mut Frame) {
  let text = vec![
    Line::from(vec![
      Span::raw("Status: "),
      Span::styled("OK", Style::new().fg(Color::Green).bold()),
    ]),
    Line::from("A shorter way to style text".yellow().italic()),
  ];

  let paragraph = Paragraph::new(text)
    .block(Block::bordered().title("Report"))
    .wrap(Wrap { trim: true });

  frame.render_widget(paragraph, frame.area());
}
```

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use ratatui::crossterm::event;

fn main() -> std::io::Result<()> {

  // Run TUI app
  ratatui::run(|terminal| {
    loop {

      // Draw text
      terminal.draw(draw)?;

      // Process event
      if event::read()?.is_key_press() {
        break Ok(());
      }
    }
  })
}
```

## Events and application state

An interactive program repeats three steps:
1. Draw the state.
2. Wait for an event.
3. Update the state.

A clean way to organise this, is:
- One *struct* for the *data*.
- One *method* for *each step*.

Let use create an `App` structure that contains a counter and a boolean
value for controlling when to quit the program:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

#[derive(Default)]
struct App {
  count: i64,
  exit: bool,
}
```

We first create a `run()` method that handles the whole process:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use ratatui::DefaultTerminal;

impl App {
  fn run(&mut self, terminal: &mut DefaultTerminal) -> std::io::Result<()> {
    while !self.exit {
      terminal.draw(|frame| self.draw(frame))?;
      self.handle_events()?;
    }
    Ok(())
  }
}
```

The *draw* step is handled by the `draw()` method:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use ratatui::Frame;
use ratatui::widgets::{Block, Paragraph};

impl App {
  fn draw(&self, frame: &mut Frame) {
    let block = Block::bordered().title("Counter (Up/Down, q quits)");
    let text = Paragraph::new(format!("Count: {}", self.count))
      .centered()
      .block(block);
    frame.render_widget(text, frame.area());
  }
}
```

The *events* & *update* steps are handled by the
`handle_events()` method.
The usage of `as_key_press_event()` inside the following method,
`handle_events()`, matters.
Some platforms, [Windows](https://en.wikipedia.org/wiki/Microsoft_Windows)
among them, also report *key releases*, so a
program that ignores the event kind can react twice to the same key:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use ratatui::crossterm::event::{self, KeyCode};

impl App {
  fn handle_events(&mut self) -> std::io::Result<()> {
    if let Some(key) = event::read()?.as_key_press_event() {
      match key.code {
        KeyCode::Up => self.count += 1,
        KeyCode::Down => self.count -= 1,
        KeyCode::Char('q') => self.exit = true,
        _ => {}
      }
    }
    Ok(())
  }
}
```

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

fn main() -> std::io::Result<()> {
  ratatui::run(|terminal| App::default().run(terminal))
}
```

## Stateful widgets

Some widgets must remember something between frames, even though the widget
itself is rebuilt each time.
A `List` needs to know which item is selected and
how far it has scrolled.
We keep that information in a `ListState` inside our application
and lend it to the widget with the `frame.render_stateful_widget()`
method.

As an illustration, we present here a *TO-DO list* application.
It combines:
- Layout.
- A stateful list.
- Text input.
- Two input modes:
  - *Normal mode* in which letters are commands.
  - *Insert mode* in which letters are typed into the new task.

We start by importing the needed objects:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use ratatui::layout::{Constraint, Layout, Position};
use ratatui::style::{Modifier, Style, Stylize};
use ratatui::text::Line;
use ratatui::widgets::{Block, List, ListItem, ListState, Paragraph};
```

We define a `Task` structure for the to-do list:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

struct Task {
  title: String,
  done: bool,
}
```

We define the two modes inside a enum:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

#[derive(Default, PartialEq)]
enum Mode {
  #[default]
  Normal,
  Insert,
}
```

The we define the `App` structure that stores the required fields:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

#[derive(Default)]
struct App {
  tasks: Vec<Task>,
  list_state: ListState,
  mode: Mode,
  input: String,
  exit: bool,
}
```

The `run()` method defines the loop and call the `draw()` and
`handle_key()` methods:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use ratatui::DefaultTerminal;

impl App {
  fn run(&mut self, terminal: &mut DefaultTerminal) -> std::io::Result<()> {
    while !self.exit {
      terminal.draw(|frame| self.draw(frame))?;
      if let Some(key) = event::read()?.as_key_press_event() {
        self.handle_key(key.code);
      }
    }
    Ok(())
  }
}
```

The `handle_key()` method handles the two modes:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use ratatui::crossterm::event::{self, KeyCode};

impl App {
  fn handle_key(&mut self, code: KeyCode) {
    match self.mode {
      Mode::Normal => match code {
        KeyCode::Char('q') => self.exit = true,
        KeyCode::Char('a') => self.mode = Mode::Insert,
        KeyCode::Down | KeyCode::Char('j') => self.list_state.select_next(),
        KeyCode::Up | KeyCode::Char('k') => self.list_state.select_previous(),
        KeyCode::Char(' ') => self.toggle_selected(),
        KeyCode::Char('d') => self.delete_selected(),
        _ => {}
      },
      Mode::Insert => match code {
        KeyCode::Enter => self.add_task(),
        KeyCode::Esc => {
          self.input.clear();
          self.mode = Mode::Normal;
        }
        KeyCode::Backspace => {
          self.input.pop();
        }
        KeyCode::Char(c) => self.input.push(c),
        _ => {}
      },
    }
  }
}
```

The following method allows to add a new task into the list:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

impl App {
  fn add_task(&mut self) {
    let title = self.input.trim().to_string();
    if !title.is_empty() {
      self.tasks.push(Task { title, done: false });
      self.list_state.select(Some(self.tasks.len() - 1));
    }
    self.input.clear();
    self.mode = Mode::Normal;
  }
}
```

Toggle task selection:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

impl App {
  fn toggle_selected(&mut self) {
    if let Some(i) = self.list_state.selected()
        && let Some(task) = self.tasks.get_mut(i) {
      task.done = !task.done;
    }
  }
}
```

Delete selected task:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

impl App {
  fn delete_selected(&mut self) {
    if let Some(i) = self.list_state.selected()
      && i < self.tasks.len() {
      self.tasks.remove(i);
    }
  }
}
```

The `draw()` method is quite big now, even if the application is simple:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use ratatui::Frame;

impl App {
  fn draw(&mut self, frame: &mut Frame) {
    let [list_area, input_area, help_area] = Layout::vertical([
      Constraint::Fill(1),
      Constraint::Length(3),
      Constraint::Length(1),
    ])
    .areas(frame.area());

    let items: Vec<ListItem> = self
      .tasks
      .iter()
      .map(|task| {
        let mark = if task.done { "[x]" } else { "[ ]" };
        let line = Line::from(format!("{mark} {}", task.title));
        let line = if task.done { line.dim() } else { line };
        ListItem::new(line)
      })
      .collect();

    let list = List::new(items)
      .block(Block::bordered().title("To-do"))
      .highlight_style(Style::new().add_modifier(Modifier::REVERSED))
      .highlight_symbol("> ");

    frame.render_stateful_widget(list, list_area, &mut self.list_state);

    let input = Paragraph::new(self.input.as_str())
      .block(Block::bordered().title("New task"));
    frame.render_widget(input, input_area);

    let help = match self.mode {
      Mode::Normal => "a: add  space: toggle  d: delete  j/k: move  q: quit",
      Mode::Insert => "Enter: save  Esc: cancel",
    };
    frame.render_widget(help, help_area);

    if self.mode == Mode::Insert {
      // +1 skips the border of the input box.
      let width = Line::from(self.input.as_str()).width() as u16;
      let x = input_area.x + 1 + width.min(input_area.width.saturating_sub(3));
      frame.set_cursor_position(Position::new(x, input_area.y + 1));
    }
  }
}
```

The `main()` function, on the other hand, is a one-liner:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

fn main() -> std::io::Result<()> {
  ratatui::run(|terminal| App::default().run(terminal))
}
```
