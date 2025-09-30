This page shows you how to contribute translation for this project.

The currently supported languages are English and Chinese.

This page doesn't include how to fork and open pull requests. Just ask copilot if you don't know what to do.

**The source you will be translating from is English.**

## Step 1: Set up Qt Linguist

If you already have Qt Creator installed, then you probably already have Qt Linguist installed together.

If that's not the case, you can get it from here: [Qt Linguist](https://download.qt.io/linguist_releases/)

> [!NOTE]
> However, you might have problem generating new language files, and I don't know how to solve that. You can open a issue to request adding a new language if you cannot add it by yourself.

## Step 2: Get the .ts file ready

> [!IMPORTANT]
> **Before you continue, check these questions first:**
- Are you creating translation for a **new language** or completing/updating/correcting a **existing translation**?
  - Creating a new language: goto [Creating a New Language](#Creating_a_New_Language)
  - Completing/Updating/Correcting a existing translation: goto [Modifying Translation](#Modifying_Translation)

### Creating a New Language
1. Open CMakeLists.txt and find this line (or similar one):

```cmake
set(TS_FILES RePKG_GUI_zh_CN.ts)
```

and add the language you wants to translate. You need to know the locale code for your language.

For example, I want to add zh_TW (Chinese Traditional), then I add `RePKG_GUI_zh_TW.ts` to the line:

```cmake
set(TS_FILES RePKG_GUI_zh_CN.ts RePKG_GUI_zh_TW.ts)
```

2. build the target `update_translations`.

You can use whatever tool you want to build the target, like CMake Tools for Visual Studio Code, or QtCreator.

### Modifying Translation
1. You need to know the locale code for the language you want to modify.

For example, `zh_CN` stands for Chinese Simplified.

## Step 3: Translate strings

Once you are done with the .ts file, you can start to translate using Qt Linguist.

Open the ts file with Linguist. You should now see a list of strings.

Edit the translation below, and mark the entry as completed once you finished.

You can see the preview on the right.

<img width="1504" height="1247" alt="Linguist" src="https://github.com/user-attachments/assets/640c67d8-d191-4af9-a0bf-099330effec2" />

## Step 4: Submit

Open a pull request, and wait for the branch to be merged.

> [!NOTE]
> Your branch will not be accepted if it is for translation, but have done other things in the code.
