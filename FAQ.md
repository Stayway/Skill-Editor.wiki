
---

## 📄 **Página 7: FAQ.md**

```markdown
# ❓ Frequently Asked Questions

## General Questions

### What is this tool for?
This is a graphical editor for Lineage 2 server skill files. It allows server administrators and developers to modify, create, and manage skills without manually editing XML.

### Which server versions are supported?
Any server that uses the standard L2J/aCis XML format:
- **L2J** (all versions)
- **aCis**
- **L2Emu**
- **Mobius**
- **Custom servers** using similar format

### Do I need to know XML to use this?
Basic understanding helps, but the GUI makes it accessible. The tool shows all properties in organized tables.

### Is this tool free?
Yes! It's completely open-source under the MIT License.

### Can I use this on my private server?
Absolutely! That's exactly what it's designed for.

## Installation & Setup

### Why won't the JAR file open?
Make sure Java 25+ is installed:
```bash
java -version

**### If Java is installed, try running from terminal:**
java -jar LineageSkillEditor-2.0.0.jar

Can I run this on Mac/Linux?
Yes! Java is cross-platform. The tool works on Windows, macOS, and Linux.

The program says "Java not found"
Download and install Java 25 from [oracle.com](https://www.oracle.com/java/technologies/downloads/)

Usage Questions
How do I create a new skill?
Click the New button in the toolbar

A new skill appears with the next available ID

Fill in the attributes in the editor tabs

Click Save Changes

Why are some skills highlighted in blue?
Skills with enchant groups (enchantGroup1, enchantGroup2, etc.) appear with a blue background for easy identification.

Can I edit multiple skills at once?
Not directly, but you can use the Clone feature to duplicate a skill and then modify it.

How do I add a new table?
Go to the Tables tab

Click Add Table

Enter the table name (e.g., #newPower)

Add space-separated values (one per skill level)

How do I add a new set property?
Go to the Sets tab

Click Add Set

Enter the property name (e.g., icon)

Enter the value (e.g., icon.skill0400)

What's the difference between A1, A2, and P operate types?
A1: Active skill (immediate effect)

A2: Active skill with potential effects/debuffs

P: Passive skill (always active)

T: Toggle skill (can be turned on/off)

Troubleshooting
The XML won't load. What's wrong?

Common issues:

File format not recognized (root element should be <list>)

XML syntax errors (use an XML validator)

File encoding issues (should be UTF-8)

File is empty or corrupted

I changed a skill but the game doesn't see it
Make sure you clicked Save Changes before saving the file

Verify the file was saved to the correct location

Check game/server cache (may need restart)

Some servers require a reload command

The program feels slow with large files
Large skill files (5000+ skills) may take a few seconds to load. The search filter helps navigate quickly.

I get "ArrayIndexOutOfBoundsException"
This usually happens when a table doesn't have the right number of values for the skill's level count. Check your tables.

The language menu shows gibberish
Make sure the language files are in the correct location (src/main/resources/) and properly encoded (UTF-8).

Features
Can I undo changes?
Text fields support Ctrl+Z undo. For table/set changes, you'll need to manually revert.

Is there a dark mode?
Yes! Click Tools → Theme → Dark Mode to toggle.

Can I export to Excel?
Use Tools → Export to CSV to create a CSV file that opens in Excel.

How do I change the language?
Tools → Language and select your preferred language.

Does it remember my last opened file?
Yes! The last directory is saved automatically.

Can I customize the toolbar icons?
Yes, replace the PNG files in src/main/resources/icons/ (55x20 pixels recommended).

Development
Can I contribute?
Absolutely! See the [GitHub repository](https://github.com/Stayway/Skill-Editor) for contribution guidelines.

How do I add a new language?
Check the [Internationalization](https://internationalization/) guide.

Where are the icons stored?
In src/main/resources/icons/. You can add your own PNG files.

How do I report a bug?
Open an issue on GitHub: [Issues page](https://github.com/Stayway/Skill-Editor/issues)

Support
I found a bug. Where do I report?
Open an issue on GitHub with:

Description of the problem

Steps to reproduce

Error messages (if any)

Your XML file (if possible)

Is there documentation for developers?
The source code is well-commented. Check the Javadoc in each class.

How do I contact the author?
You can reach out via GitHub: [@Stayway](https://github.com/Stayway)