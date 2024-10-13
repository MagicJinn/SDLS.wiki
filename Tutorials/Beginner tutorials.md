Welcome, delicious friends! This page is designed to be a comprehensive guide for those new to modding Sunless Sea, particularly using SDLS. It covers all aspects of modding currently supported by SDLS, and provides detailed instructions on getting started, editing existing content, creating new stories, and more!

A basic understanding of coding concepts, particularly how JSON and JavaScript organize and store values, is recommended. While Sunless Sea is written in C#, many of the concepts still apply. A short introduction to JSON can be found here: [What is JSON?](https://attacomsian.com/blog/what-is-json)

This guide can only take you so far. If you're stuck or want to see how things work in practice, take a look at the JSON files in `%localappdata%low/Failbetter Games/Sunless Sea`. Checking out how the basegame's JSON files work is a great way to learn by example. To find examples more suited to SDLS, you can download any mod that has a SDLS version.

## Editing existing content

While you may be eager to add new content to the game, knowing how to understand and edit existing content is a crucial tool in a Sunless Sea modder's toolkit. Part of this is understanding JSON structure, as mentioned in the introduction, but knowing how the game's content itself is structured is also extremely important. When adding new content to the game, you need to ensure it integrates smoothly with the existing content to make it accessible.

To get you started, you're gonna need a text editor. While you can technically make due with Windows' Notepad, this is not recommended at all. It's able to open, edit and save JSON files, but formatting and organisation are also essential to having a sustainable workflow.

Below are a few options for text editors/IDE's. This is not an exhaustive list, meaning there are many more options out there that might be superior, or suit your needs better.

|Editor|Features & Reasons To Use|
|-|-|
|[Notepad++](https://notepad-plus-plus.org/downloads/)|The gold standard of general text file editing, offering very good performance and limited plugin support. A good option if you need to work on extremely big files, as actions like ctrl + h are significantly faster than in other IDE's. No built in auto-formatting, which is highly recommended.|
|[Visual Studio Code](https://code.visualstudio.com/Download)|The cooler Visual Studio! Great UI, built-in JSON formatter, and an amazing extension ecosystem. A standout feature, [Breadcrumbs](https://code.visualstudio.com/docs/getstarted/userinterface#_breadcrumbs), helps keep things organized during JSON editing.|
|[VSCodium](https://github.com/VSCodium/vscodium/releases)|For Microsoft haters. Raw source code for Visual Studio Code, without the Microsoft additions. All the great features of VSCode, but you might run into problems installing certain extensions.|
|[Cursor](https://www.cursor.com/)|Visual Studio Code fork with AI integration. Good for people who want to use AI to improve their workflow.|

