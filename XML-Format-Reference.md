
---

## 📄 **Página 4: XML-Format-Reference.md**

```markdown
# 📋 XML Format Reference

## Skill Structure Overview

```xml
<skill id="400" levels="10" name="Tribunal" enchantGroup1="2" enchantGroup2="2">
    <!-- Optional comments -->
    
    <!-- Tables (level-based values) -->
    <table name="#power">924 1054 1146 1240 1337 1437 1538 1639 1741 1841</table>
    <table name="#mpConsume">52 56 58 60 62 64 66 68 70 72</table>
    
    <!-- Sets (properties) -->
    <set name="icon" val="icon.skill0400" />
    <set name="operateType" val="A2" />
    <set name="targetType" val="ONE" />
    <set name="castRange" val="40" />
    <set name="power" val="#power" />
    <set name="mpConsume" val="#mpConsume" />
    
    <!-- Conditions (usage restrictions) -->
    <conditions msgId="113">
        <using kind="SWORD,BLUNT" />
    </conditions>
    
    <!-- Effects (skill effects) -->
    <effects>
        <effect name="PhysicalDamage" />
        <effect name="Debuff">
            <mul stat="critRate" val="0.7" />
        </effect>
    </effects>
</skill>


Attribute | Required | Description | Example
-- | -- | -- | --
id | ✅ | Unique skill identifier | id="400"
levels | ✅ | Number of skill levels | levels="10"
name | ✅ | Display name | name="Tribunal"
enchantGroup1 | ❌ | First enchant configuration | enchantGroup1="2"
enchantGroup2 | ❌ | Second enchant configuration | enchantGroup2="2"
enchantGroup3 | ❌ | Third enchant configuration | enchantGroup3="2"
enchantGroup4 | ❌ | Fourth enchant configuration | enchantGroup4="2"


Name | Description | Example Values
-- | -- | --
icon | Icon path | "icon.skill0400"
operateType | Operation type | "A1", "A2", "P", "T"
targetType | Target type | "SELF", "ONE", "AURA", "PARTY", "CLAN"
mpConsume | MP cost | "52", "#mpConsume"
hpConsume | HP cost | "0", "10"
itemConsumeId | Item consumed | "1785" (Soul Ore)
itemConsumeCount | Number of items | "5", "#itemConsumeCount"
castRange | Casting range | "40", "150", "600"
effectRange | Effect range | "400", "650", "1100"
hitTime | Casting time (ms) | "1300", "2000", "3000"
reuseDelay | Cooldown (ms) | "4000", "15000", "300000"
power | Base power | "924", "#power"
magicLevel | Magic level | "55", "#magicLevel"
abnormalTime | Buff/debuff duration | "30", "60", "120"
abnormalType | Abnormal type | "STUN", "BLEEDING", "SILENCE"

### **Rules:**
Values are space-separated
Number of values must match the skill's levels attribute
Tables can be referenced in sets using #tableName

**### Example:**
<table name="#power">924 1054 1146 1240 1337 1437 1538 1639 1741 1841</table>
<set name="power" val="#power" />

**### <conditions> Tags**
Define when the skill can be used:

<conditions msgId="113" addName="1">
    <!-- Multiple conditions can be combined -->
    <using kind="SWORD,BLUNT" />
    <target race="UNDEAD" />
    <target mindistance="200" />
    <player hp="30" />
    <player Charges="5" />
    
    <!-- Complex conditions with AND -->
    <and>
        <using kind="SWORD" />
        <player hp="50" />
    </and>
</conditions>

**### <effects> Tags**
Define what the skill does:

<effects>
    <!-- Damage effect -->
    <effect name="PhysicalDamage" />
    
    <!-- Debuff effect -->
    <effect name="Debuff">
        <mul stat="critRate" val="0.7" />
        <sub stat="runSpd" val="30" />
    </effect>
    
    <!-- Buff effect -->
    <effect name="Buff">
        <add stat="pAtk" val="100" />
        <mul stat="pAtkSpd" val="1.2" />
    </effect>
    
    <!-- Defense trait modification -->
    <effect name="DefenceTrait">
        <param SWORD="-12" />
        <param BLUNT="-12" />
        <param DAGGER="-12" />
    </effect>
    
    <!-- Over-time effects -->
    <effect name="DamOverTime" ticks="5">
        <param power="100" />
    </effect>
    
    <!-- Summon effect -->
    <effect name="Summon">
        <param npcId="14839" />
    </effect>
</effects>

