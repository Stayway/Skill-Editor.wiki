Welcome to the Skill-Editor wiki!
# 🛠️ Mobius Lineage Skill Editor - Documentação Completa

Bem-vindo à documentação oficial do Mobius Lineage Skill Editor, uma ferramenta gráfica profissional para editar skills de servidores Lineage 2.

---

## 📋 Índice
- [Sobre o Projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Como Usar](#como-usar)
- [Interface do Editor](#interface-do-editor)
- [Formato XML](#formato-xml)
- [Internacionalização](#internacionalização)
- [Compilar do Código Fonte](#compilar-do-código-fonte)
- [Perguntas Frequentes](#perguntas-frequentes)
- [Changelog](#changelog)

---

## 📖 Sobre o Projeto

O **Mobius Lineage Skill Editor** é uma ferramenta cross-platform desenvolvida em Java para editar arquivos XML de skills de servidores Lineage 2. Suporta formatos avançados com grupos de enchant, tabelas por nível e definições complexas de skills.

**Autor:** [@Stayway](https://github.com/Stayway)  
**Licença:** MIT  
**Repositório:** [https://github.com/Stayway/Skill-Editor](https://github.com/Stayway/Skill-Editor)

---

## ✨ Funcionalidades

| Categoria | Funcionalidades |
|-----------|-----------------|
| 📂 **Arquivos** | Carregar e salvar XML de skills no formato nativo |
| 🔍 **Busca** | Filtro em tempo real por ID ou nome |
| ✏️ **Edição** | Modificar todos os atributos das skills |
| 📋 **Clone** | Duplicar skills existentes |
| ➕ **Criação** | Adicionar novas skills com ID automático |
| 🗑️ **Exclusão** | Remover skills indesejadas |
| 📊 **Tabelas** | Editar valores por nível (espaçados) |
| ⚙️ **Sets** | Gerenciar propriedades das skills |
| 📤 **Exportação** | Salvar como CSV para análise |
| ✅ **Validação** | Verificar integridade das skills |
| 🌓 **Temas** | Alternar entre claro e escuro |
| 🌐 **Idiomas** | Suporte a múltiplos idiomas |
| 💾 **Memória** | Lembra último diretório usado |

---

## ⚙️ Requisitos

- **Java 25** ou superior
- **Maven 3.9+** (para compilar)
- Sistema operacional: Windows, macOS ou Linux

---

## 📥 Instalação

### Opção 1: Download do JAR (Recomendado)
Baixe a última versão na página de [Releases](https://github.com/Stayway/Skill-Editor/releases)

### Opção 2: Compilar do código fonte
```bash
git clone https://github.com/Stayway/Skill-Editor.git
cd Skill-Editor
mvn clean compile assembly:single

O JAR será gerado em target/LineageSkillEditor-2.0.0.jar
--Bash---
java -jar LineageSkillEditor-2.0.0.jar

🎮 Como Usar
Primeiros Passos
Abra o programa: java -jar LineageSkillEditor-2.0.0.jar
Carregue um XML: File → Open XML (ou ícone da pasta)
Navegue pelas skills: Use a lista à esquerda
Selecione uma skill: Clique para editar
Salve as alterações: File → Save XML

Atalhos de Teclado
-- | --
Ctrl + O | Abrir XML
Ctrl + S | Salvar XML
Ctrl + Z | Desfazer (em campos de texto)

🖥️ Interface do Editor
Painel Esquerdo - Lista de Skills
Busca: Filtra em tempo real por ID ou nome
Destaque: Skills com enchant groups aparecem em azul
Seleção: Clique para carregar no editor

