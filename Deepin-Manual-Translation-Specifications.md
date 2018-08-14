## Manual Structure

The folder structure of manual is specified as below:

![hierarchy](https://images-cdn.shimo.im/ZCQqdIwib4wVegu3/deepin_repair.png!thumbnail)

* "common" folder stores manual logo in svg format.
* Language folders named by en_US, zh_CN, and language abbreviations as in https://www.transifex.com/explore/languages/.
* “icon” folder stores icons in svg format.
* "jpg" folder stores screenshots in jpg format;
* index.md is the markdown file of manuals.

## Writing Specification

### 2.1 Link to icons and screenshots

* Link to icon, example: `![Enter](icon/Enter.svg)`, displaying "Enter" icon in "icon" folder;
* Link to screenshot, example: `![1|search](jpg/search.jpg)`, displaying "search" picture in "jpg" folder, 0 - show the picture in its original size, 1 - show the picture in full page.

### 2.2 Link to other contents

In Deepin Manual, some contents are linked to the same manual or other manuals. 

#### Internal link: `[title](#title)`.

> Example: On Deepin Store interface, select `[Exit](#Exit)` in the main menu.

Click the blue "Exit", it will jump to "Exit" section in that manual.

![store](https://images-cdn.shimo.im/lscbIQXFofMmprrW/clipboard_2018_08_14_09_10.png!thumbnail)

#### External link: `[title](dman:///manualname#title)`.

> Example：To update the applications, you can set in Control Center, specific operations refer to `[Update Settings](dman:///dde#Update Settings)`.。

- dde is the manual name of Desktop Environment.

![dde](https://images-cdn.shimo.im/LPsLW0nXYTk2lUSJ/clipboard_2018_08_14_09_11.png!thumbnail)


## Notices and Requirements

### 3.1 Which file should be translated?

The translator only needs to translate index.md file; and replace the screenshots in your language if you want (not required).
The folder and file names should not be translated.

### 3.2 What should be noticed when translating index.md file?

In source code mode of index.md file, besides the text, the title in internal and external links should be translated as the linked manual, while the icon and picture links should not be translated.
For example:
Chinese:
``` markdown
### 更新/升级应用

如果您需要更新和升级应用，可以通过控制中心来设置更新和升级应用，具体操作请参阅 [更新设置](dman:///dde#更新设置)。

> ![notes](icon/notes.svg)：除了更新和升级应用，如果系统版本存在更新，您还可以通过控制中心更新和升级系统。
```
English:
``` markdown
### Update/Upgrade Application

To update the applications, you can set in Control Center, specific operations refer to [Update Settings](dman:///dde#Update Settings).

> ![notes](icon/notes.svg): Besides update the applications, you also can update and upgrade the system in Control Center.
```
Note: If in dde (Desktop Environment) manual, the title "Update Settings" was changed to "Update and Upgrade", then [Update and Upgrade](dman:///dde#Update and Upgrade) should be used in Deepin Store English manual.

## 3.3 Requirements

1. Title in same structure: It is better to keep the title of the same level in the same structure, such as the unified noun phrases in first level, and verb-object phrases in second level, for instance: basic operations, main interface, application management and so on.
2. Technical terms, writing style, etc., should be unified in the whole text.
3. Some manuals are currently linked to manual of desktop environment, so it is recommended to translate desktop environment manual at first.
4. Both the index.md file in Chinese and English can be used to translate to your language.

### Preview your manual

Open Deepin File Manager, in the language folder (including icon, jpg, index.md), right-click in the blank area and select "Open in terminal", enter "dman ./index.md" to preview your manual. 

![preview](https://images-cdn.shimo.im/FWpUGyejxyA9bKNd/image.png)

### Markdown Tools

You can download the markdown editor from Deepin Store.
The following are the commonly used markdown tools.
* Windows: markdownpad2
* Linux: haroopad, Typora