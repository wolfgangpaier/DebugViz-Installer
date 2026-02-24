# TensorVisualizer

A VS Code / Cursor extension that visualizes **NumPy arrays** and **PyTorch tensors** while debugging. It opens a side panel with heatmaps, image view, zoom, pan, and per-cell value inspection.

## Features

- **Visualize variables** — Use **Visualize Tensor** from the debugger’s Variables panel, Watch list, or by right-clicking a variable name in the editor (when paused).
- **Editable variable list / expressions** — You can type and evaluate Python expressions, not only inspect existing variables:
  - **Double-click** (or **Enter** / **F2** when the list has focus) on a variable list entry to make it editable.
  - Enter a Python expression (e.g. `x * 2`, `torch.relu(x)`, `np.mean(x, axis=0)`) and press **Enter** to evaluate and visualize the result.
  - **Escape** cancels editing. Only **numpy** (`np` / `numpy`), **torch**, and variables already in the visualizer list can be used; builtins and imports are restricted in expressions.
  - The list shows your expression as the label; inspection uses an internal variable under the hood and the same pipeline as normal tensors.
- **Resizable variable list** — Drag the right edge of the variable list (or the thin handle) left/right to change its width (140–600 px).
- **Per-variable zoom & pan** — Each inspected tensor/array has its own zoom and pan; switching variables restores that variable’s last view.
- **Align** (Display Options) — When checked, all variables share the same zoom/pan (the current view is applied and kept in sync for all). When unchecked, each variable keeps its own view; unchecking does not change any current view.

## Supported types

- **NumPy** `ndarray`
- **PyTorch** tensors (bfloat16/float16 and similar are converted to float32 for display)

Other types show a clear error and are not added.

## Usage

1. Start a debug session and pause (e.g. at a breakpoint).
2. From **Variables** or **Watch**: right-click a variable → **Visualize Tensor**.
3. Or in the editor: right-click a variable name → **Visualize Tensor**.
4. In the TensorVisualizer panel you can switch between variables, edit entries to evaluate expressions, resize the list, and use Default / Heatmap / Image modes with zoom, pan, and display options.
