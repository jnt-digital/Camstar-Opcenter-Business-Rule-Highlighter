# Business Rule Highlighter

<p>
  <img src="assets/banner.png" alt="JnT Digital. Business Rule Highlighter, colors for Opcenter Execution CLFs in Notepad++." width="100%">
</p>

A language file for Notepad++ that colors and folds CLFs, the business rules of Opcenter Execution (formerly Camstar). Its colors are for the light mode.

<p>
  <img src="assets/clf-colors.png" alt="The same nine lines of an invented CLF twice. Left in one color, right with colors for the comment, control words, functions, variables and texts." width="100%">
</p>

An invented CLF in Notepad++:

<p>
  <img src="assets/notepad-clf.png" alt="Screenshot of Notepad++ with a colored CLF of 21 lines. Each block in curly brackets can be folded at the left side." width="100%">
</p>

## Install

1. Open [Camstar-BusinessRule.xml](Camstar-BusinessRule.xml) and press *Download raw file*.
2. In [Notepad++](https://notepad-plus-plus.org/downloads/) open *Language > User Defined Language > Define your language...*, press *Import...* and choose the file.
3. Open a CLF and choose *CAMSTARBR* in the menu *Language*.

**Colors without step 3:** in the window *Define your language...* choose *CAMSTARBR* at *User language* and enter `clf` at *Ext.*. Then each file with the extension `.clf` gets the colors when you open it.

## What you see

| In the CLF | What it is |
|---|---|
| `if`, `else`, `foreach`, `while`, `call`, `throw`, `return` | Control words |
| `setfieldex`, `IsFieldDefined`, `GetListCount` and others | Functions |
| `CLF::`, `Transaction::`, `LabelId::` | Variables and labels |
| `Boolean`, `Integer`, `String` and others | Types |
| `"text"` | Text |
| `//` | Comment, to the end of the line |

The file knows 345 functions. A function that is not in the list stays without color. You can add it in the window *Define your language...*, on the tab *Keywords Lists*, in the *1st group*.

## Work with a long CLF

| You want to | Do this |
|---|---|
| Fold or unfold everything | `Alt+0` or `Alt+Shift+0` |
| Fold or unfold one level, for example level 1 | `Alt+1` or `Alt+Shift+1` |
| Fold or unfold the block at the cursor | `Ctrl+Alt+F` or `Ctrl+Alt+Shift+F` |
| Mark a line, go to the next or the previous mark | `Ctrl+F2`, then `F2` or `Shift+F2` |

The same CLF folded with `Alt+1`:

<p>
  <img src="assets/notepad-clf-folded.png" alt="Screenshot of Notepad++ with the same CLF. The two blocks of level 1 are folded to one line each." width="100%">
</p>

## More tools

- [Transaction Log Highlighter](https://github.com/jnt-digital/Camstar-Opcenter-Transaction-Log-Highlighter) colors transaction logs in Notepad++.
- [JnTTools](https://github.com/jnt-digital/JnTTools) shows our other tools for Opcenter Execution. They have their own license.

## License

The language file is free under the [GNU General Public License, version 3](LICENSE.txt) or any later version. It needs no license file from JNT Digital.

## Questions and problems

Write to [jan.tichy@jnt-digital.net](mailto:jan.tichy@jnt-digital.net). Please do not put a CLF of your company into a GitHub issue, because everyone can read it.

## About JnT Digital

Your Opcenter Execution Partner. More at [www.jnt-digital.net](https://www.jnt-digital.net).

The tools are not products of Siemens. Siemens, Opcenter and Camstar are names of Siemens or its affiliates and only say what the tools work with.
