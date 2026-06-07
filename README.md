# 🎨 Kivy UI Designer v3.1

> **A fully responsive, browser-based visual designer for Kivy (Python) applications with intelligent layout parenting.**

![Kivy UI Designer Screenshot](screen.png)

---

## 👨‍💻 Developer

**Husam Doughmosch**

- 🔗 [LinkedIn](https://www.linkedin.com/in/husam-doughmosch/)
- 🐦 [X (Twitter)](https://x.com/HusamDoughmosch)
- 🐙 [GitHub](https://github.com/Hdoughmosch)

---

## ✨ Features

### 🖱️ Visual Widget Design
- **Drag & Drop** interface for placing Kivy widgets on a canvas
- **13 Built-in Widgets**: Button, Label, TextInput, Image, CheckBox, Slider, Switch, Spinner, ProgressBar, BoxLayout, GridLayout, ScrollView
- **Real-time Preview** with pixel-perfect Kivy-style rendering

### 📦 Smart Layout Parenting System
- **Drag-to-Layout**: Click inside a layout to automatically parent new widgets
- **Auto-Arrangement**: Children follow true Kivy layout rules:
  - **BoxLayout (vertical)**: Children stack vertically with equal height
  - **BoxLayout (horizontal)**: Children stack horizontally with equal width
  - **GridLayout**: Children arranged in configurable grid columns
  - **ScrollView**: Contains one child that fills the entire view
- **Move With Parent**: Drag a layout and all children move together
- **Resize & Re-Arrange**: Resize a layout and children auto-adjust

### 🎨 Properties Panel
- **Layout Positioning**: Edit `pos_x`, `pos_y`, `size_x`, `size_y` as percentage of screen
- **Kivy Properties**: Edit all widget-specific properties (text, colors, values, etc.)
- **Color Pickers**: Visual color selection with hex input
- **Parent/Child Management**: 
  - "📎 Add to Layout" buttons to attach widgets to layouts
  - "🔗 Detach from Layout" button to remove from parent
  - Visual child badge indicators

### 💻 Code Generation
- **Dual Export**: Generate both **Python** and **KV Language** code
- **Layout-Aware**: Children inside layouts get **NO** `pos_hint`/`size_hint` — only their specific properties
- **Syntax Highlighting**: Beautiful code display with color-coded keywords
- **One-Click Export**: Download `.py` or `.kv` files instantly
- **Copy to Clipboard**: Quick copy for pasting into your IDE

### 🔄 History & Undo
- **Full Undo/Redo Stack** (50 states)
- **Keyboard Shortcuts**: `Ctrl+Z` / `Ctrl+Y`
- **Auto-Save State**: Every action is tracked

### 📐 Responsive Design
- **Collapsible Panels**: Toggle left palette and right properties panel
- **Resizable Panels**: Drag edges to resize (180px - 380px)
- **Auto-Fitting Canvas**: Canvas automatically fits available space
- **Mobile Support**: Touch-friendly with responsive breakpoints
- **Zoom Controls**: Zoom in/out from 50% to 200%

### 💾 Project Management
- **Save Projects**: Export entire project as JSON
- **Load Projects**: Restore previous designs from JSON files
- **Persistent Panel State**: Panel visibility remembered across sessions

---

## 🚀 Quick Start

### Prerequisites
```bash
pip install bottle
```

### Run the Designer
```bash
python kivy_designer_responsive.py
```

### Open in Browser
Navigate to: **http://localhost:8080**

---

## 📖 Usage Guide

### 1. Placing Widgets
1. Click any widget in the **left palette** (Button, Label, BoxLayout, etc.)
2. Click on the **canvas** to place it as a top-level widget
3. **OR** click **inside an existing layout** to place it as a child

### 2. Working with Layouts
1. Place a **BoxLayout**, **GridLayout**, or **ScrollView**
2. Resize it to your desired size
3. Place other widgets **inside** it — they automatically become children
4. Children auto-arrange according to Kivy layout rules

### 3. Managing Parent/Child Relationships
- **Select a child widget** → Properties panel shows "🔗 Detach from Layout"
- **Select an unparented widget** → Properties panel shows "📎 Add to [Layout #X]" buttons
- **Drag a layout** → All children move with it
- **Resize a layout** → Children re-arrange automatically

### 4. Exporting Code
- Click **⇓ .py** to download Python code
- Click **⇓ .kv** to download KV Language code
- Click **📋** to copy current code to clipboard
- Switch between **Python** and **KV Lang** tabs in the code panel

### 5. Keyboard Shortcuts
| Shortcut | Action |
|----------|--------|
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `Ctrl+D` | Duplicate selected widget |
| `Ctrl+S` | Save project |
| `Delete` | Delete selected widget |
| `Arrow Keys` | Nudge selected widget |
| `Escape` | Cancel placement |

---

## 🏗️ Architecture

### Tech Stack
- **Backend**: Python 3 + Bottle (micro web framework)
- **Frontend**: Vanilla JavaScript (no build step required)
- **Styling**: CSS3 with CSS Variables for theming
- **Data**: JSON-based project serialization

### File Structure
```
kivy_designer_responsive.py  # Single-file application (all HTML/CSS/JS embedded)
├── HTML: Responsive 3-panel layout
├── CSS: Dark theme with CSS variables
└── JS: Full widget engine + layout system + code generation
```

### Layout System
```
Canvas (FloatLayout)
├── BoxLayout (pos_hint/size_hint)
│   ├── Button (child - no pos_hint/size_hint)
│   └── Label (child - no pos_hint/size_hint)
├── GridLayout (pos_hint/size_hint)
│   ├── CheckBox (child)
│   ├── Slider (child)
│   └── Switch (child)
└── ScrollView (pos_hint/size_hint)
    └── TextInput (child - fills ScrollView)
```

---

## 🎯 Code Generation Examples

### Python Output
```python
from kivy.app import App
from kivy.uix.floatlayout import FloatLayout
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.button import Button
from kivy.uix.label import Label

class MyLayout(FloatLayout):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)

        # BoxLayout (top-level with pos_hint/size_hint)
        boxlayout_0 = BoxLayout(
            orientation="vertical",
            spacing=10,
            padding=10,
            pos_hint={'x': 0.0833, 'y': 0.6167},
            size_hint=(0.5000, 0.3333),
        )

        # Button (child - no pos_hint/size_hint!)
        button_1 = Button(
            text="Button",
            font_size=14,
            color="#ffffff",
        )

        # Label (child - no pos_hint/size_hint!)
        label_2 = Label(
            text="Label",
            font_size=14,
            color="#e2e8f0",
        )

        self.add_widget(boxlayout_0)
        boxlayout_0.add_widget(button_1)
        boxlayout_0.add_widget(label_2)

class MyApp(App):
    def build(self):
        return MyLayout()

if __name__ == '__main__':
    MyApp().run()
```

### KV Language Output
```kv
<MyLayout>:
    BoxLayout:
        pos_hint: {'x': 0.0833, 'y': 0.6167}
        size_hint: 0.5000, 0.3333
        orientation: "vertical"
        spacing: 10
        padding: 10
        Button:
            text: "Button"
            font_size: 14
            color: "#ffffff"
        Label:
            text: "Label"
            font_size: 14
            color: "#e2e8f0"
```

---

## 🎨 Theme

The designer uses a **dark cyberpunk-inspired theme**:

| Token | Color | Usage |
|-------|-------|-------|
| `--bg` | `#0d0f14` | Main background |
| `--panel` | `#13161f` | Panel backgrounds |
| `--accent` | `#00e5ff` | Primary accent (cyan) |
| `--accent2` | `#7c3aed` | Secondary accent (purple) |
| `--accent3` | `#10b981` | Tertiary accent (green) |
| `--text` | `#e2e8f0` | Primary text |
| `--text2` | `#8892a4` | Secondary text |
| `--danger` | `#ef4444` | Error/danger |
| `--warn` | `#f59e0b` | Warning |

---

## 🛠️ Development

### Customizing Widgets
Add new widgets by editing the `widgets` array in the palette section and adding render logic in `makeInner()`.

### Adding Layout Types
Extend the `LAYOUTS` array and implement arrangement logic in `arrangeLayoutChildren()`.

### Code Generation
Modify `widgetCode()` for Python output and `renderKvWidget()` for KV output.

---

## 📋 Requirements

- Python 3.7+
- Bottle (`pip install bottle`)
- Modern web browser (Chrome, Firefox, Edge, Safari)

---



## 🙏 Acknowledgments

Special thanks to the Kivy framework team for creating an amazing Python UI toolkit.

---

## 📬 Contact

- 💼 [LinkedIn](https://www.linkedin.com/in/husam-doughmosch/)
- 🐦 [X (Twitter)](https://x.com/HusamDoughmosch)
- 🐙 [GitHub](https://github.com/Hdoughmosch)

---

<p align="center">
  <b>⭐ Star this repo if you find it useful! ⭐</b>
</p>
