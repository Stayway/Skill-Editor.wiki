
---

## 📄 **Página 5: Building-from-Source.md**

```markdown
# 🔨 Building from Source

## Prerequisites

- **Java Development Kit (JDK) 25** or higher
- **Maven 3.9** or higher
- **Git** (to clone the repository)

## Step-by-Step Build

### 1. Clone the Repository

```bash
git clone https://github.com/Stayway/Skill-Editor.git
cd Skill-Editor

**### Build with Maven**
# Clean and compile
mvn clean compile

# Generate JAR with dependencies (recommended for distribution)
mvn clean compile assembly:single

# Generate simple JAR (without dependencies)
mvn clean package

**### Locate the JAR**
The compiled JAR will be in:
target/LineageSkillEditor-2.0.0.jar

**### Run the Program**
java -jar target/LineageSkillEditor-2.0.0.jar

**### Import into Eclipse**
File → Import → Maven → Existing Maven Projects
Browse to the Skill-Editor folder
Select the pom.xml file
Click Finish
Run → Run As → Java Application (select SkillEditorGUI)

**### Import into IntelliJ IDEA**
File → New → Project from Existing Sources
Select the Skill-Editor folder
Choose "Import project from external model" → Maven
Click Finish
Run → Run 'SkillEditorGUI'

**### Project Structure**
skill-editor/
├── pom.xml                          # Maven configuration
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/lineage/tools/
│   │   │       ├── Skill.java           # Skill data model
│   │   │       ├── SkillManager.java    # Skill XML handling
│   │   │       ├── SkillEditorGUI.java  # Main skill editor
│   │   │       ├── Item.java            # Item data model
│   │   │       ├── ItemManager.java     # Item XML handling
│   │   │       └── ItemEditorGUI.java   # Item editor
│   │   └── resources/
│   │       ├── icons/                    # Toolbar icons
│   │       ├── logo.png                   # Application logo
│   │       ├── icon.png                   # Window icon
│   │       └── Messages_*.properties     # Language files
│   └── test/
│       └── java/                         # Unit tests
└── README.md                             # Project documentation

**## **### Troubleshooting Build Issues****

"Java version not supported"
Check your Java version:
java -version
javac -version

Must be Java 25 or higher.

**### "Maven not found"**
Install Maven or use the Maven wrapper

# Linux/Mac
./mvnw clean compile assembly:single

# Windows
mvnw.cmd clean compile assembly:single

**### "Dependencies failed to download"**
Make sure JAVA_HOME environment variable is set correctly:
# Windows
echo %JAVA_HOME%

# Linux/Mac
echo $JAVA_HOME





