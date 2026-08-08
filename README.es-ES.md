

# openCursor / openCursor

[English](#english) | [中文](#中文)

---

## Inglés

Una implementación de código abierto del flujo de trabajo central del Agente Cursor, que facilita el aprendizaje y su uso para todos. Este proyecto demuestra los procesos fundamentales detrás de la funcionalidad de Cursor Agent.

> **🎯 Nota especial**: Todo este proyecto, incluido este README.md, fue **generado automáticamente por Cursor**. El programador solo utilizó el panel de chat sin escribir ni una sola línea de código en el editor. Esto demuestra el poder del desarrollo impulsado por IA, similar a cómo herramientas CLI como Claude Code están estableciendo nuevos estándares de productividad para desarrolladores.
> 
> **🔧 Detalles técnicos**: Los prompts y herramientas utilizados en esta base de código son **réplicas de las herramientas nativas oficiales de Cursor**, proporcionando una reproducción auténtica del flujo de trabajo original de Cursor Agent.

### Características

- 🚀 **Código Abierto**: Implementación completa del flujo de trabajo central de Cursor Agent
- 🤖 **Integración con IA**: Integración predeterminada con el modelo DeepSeek AI
- 🔧 **Configuración sencilla**: Configuración simple mediante variables de entorno
- 🌐 **Compatibilidad de API**: Soporte para modelos compatibles con la API de OpenAI
- 📦 **Portabilidad**: Ejecutable binario único
- 💡 **Educativo**: Perfecto para aprender flujos de trabajo de agentes de IA

### 🎮 Ejemplo de uso

¡Ve openCursor en acción! Así es como puedes crear un juego de Serpiente completo con un solo comando:

```bash
openCursor "Write a Snake game in HTML with JavaScript. Include proper game controls, scoring system, and game over functionality. Make it responsive and visually appealing."
```

Este comando generará un juego de Serpiente completo y jugable que incluye:
- ✅ Estructura HTML con canvas
- ✅ Lógica de juego en JavaScript
- ✅ Controles de teclado (WASD o teclas de flecha)
- ✅ Seguimiento de puntuación
- ✅ Detección de fin de juego
- ✅ Diseño responsivo
- ✅ Estilos modernos

¡El agente de IA creará todos los archivos necesarios y te proporcionará un juego completamente funcional que podrás ejecutar inmediatamente en tu navegador!

### Inicio rápido

#### 1. Descarga e instalación

Descarga el binario `openCursor` y colócalo en el directorio bin de tu sistema:

```bash
# Download the binary (replace with actual download URL)
wget https://github.com/your-username/openCursor/releases/latest/download/openCursor

# Make it executable
chmod +x openCursor

# Move to system bin directory
sudo cp openCursor /usr/local/bin/

# Now you can use it from anywhere
openCursor --help
```

#### 2. Configuración

**Método 1: Variables de entorno**

Si estás utilizando zsh, añádelo a `~/.zshrc`:
```bash
export OPENAI_API_KEY="your-deepseek-api-key"
```

Si estás utilizando bash, añádelo a `~/.bashrc`:
```bash
export OPENAI_API_KEY="your-deepseek-api-key"
```

**Método 2: Configuración de modelo personalizado**

También puedes configurar otros modelos compatibles con la API de OpenAI:
```bash
export OPENAI_API_KEY="your-api-key"
export MODEL="deepseek-chat"
export BASE_URL="https://api.deepseek.com/v1"
```

#### 3. Uso

```bash
# Basic usage
openCursor "Hello, please introduce yourself"

# Programming assistance
openCursor "Write a Python function to calculate Fibonacci sequence"

# Code review
openCursor "Review this code for potential improvements"
```

### Cómo obtener la clave API de DeepSeek

1. Visita [Plataforma abierta de DeepSeek](https://platform.deepseek.com/)
2. Regístrate e inicia sesión en tu cuenta
3. Navega a la página de gestión de claves API
4. Crea una nueva clave API
5. Copia la clave y configúrala en tu entorno

📖 **Para la documentación detallada de la API y ejemplos de uso, visita**: [Documentación de la API de DeepSeek](https://api-docs.deepseek.com/zh-cn/)

### Compilación desde el código fuente

#### Requisitos previos

- **Go 1.19+**: Asegúrate de tener Go 1.19 o una versión superior instalada
- **Git**: Para clonar el repositorio
- **Make**: Para utilizar el Makefile (opcional)

Verifica tu versión de Go:
```bash
go version
```

#### Clonación y compilación

```bash
# Clone the repository
git clone https://github.com/your-username/openCursor.git
cd openCursor

# Download dependencies
go mod download

# Build the project
go build -o openCursor

# Or use Make
make build
```

#### Opciones de compilación

**Compilación estándar:**
```bash
go build -o openCursor
```

**Compilación optimizada (binario más pequeño):**
```bash
go build -ldflags="-s -w" -o openCursor
```

**Compilación en modo depuración:**
```bash
go build -gcflags="all=-N -l" -o openCursor-debug
```

#### Compilación multiplataforma

Compila para diferentes sistemas operativos y arquitecturas:

```bash
# Windows 64-bit
GOOS=windows GOARCH=amd64 go build -o openCursor.exe

# macOS 64-bit (Intel)
GOOS=darwin GOARCH=amd64 go build -o openCursor-macos-intel

# macOS 64-bit (Apple Silicon)
GOOS=darwin GOARCH=arm64 go build -o openCursor-macos-arm

# Linux 64-bit
GOOS=linux GOARCH=amd64 go build -o openCursor-linux

# Linux ARM64
GOOS=linux GOARCH=arm64 go build -o openCursor-linux-arm64
```

#### Uso del Makefile

El proyecto incluye un Makefile para tareas comunes:

```bash
# Build the project
make build

# Build for all platforms
make build-all

# Clean build artifacts
make clean

# Run tests
make test

# Install to local bin
make install
```

#### Verificación de la compilación

Tras compilar, verifica que el binario funcione correctamente:

```bash
# Check version and help
./openCursor --help

# Test with a simple query (requires API key)
export OPENAI_API_KEY="your-api-key"
./openCursor "Hello, test message"
```

#### Configuración para desarrollo

Para tareas de desarrollo:

```bash
# Install development dependencies
go mod download

# Run with go run (for testing)
go run main.go "test query"

# Run tests
go test ./...

# Format code
go fmt ./...

# Check for issues
go vet ./...
```

### Estructura del proyecto

```
openCursor/
├── cmd/                 # Command line interface
├── internal/            # Internal packages
│   ├── client/         # AI client implementation
│   └── tools/          # Tool management
├── main.go             # Application entry point
├── go.mod              # Go module definition
├── go.sum              # Go module checksums
├── Makefile            # Build automation
└── README.md           # Project documentation
```

### Contribuir

¡Damos la bienvenida a las contribuciones! No dudes en enviar issues y pull requests.

### Licencia

Licencia MIT

---

## Chino

Un proyecto de código abierto `openCursor` que implementa principalmente el flujo de trabajo central del Agente Cursor, facilitando su aprendizaje y uso. Este proyecto muestra los flujos de trabajo básicos detrás de la funcionalidad de Cursor Agent.

> **🎯 Nota especial**: Todo este proyecto, incluido este archivo README.md, fue **generado completamente por Cursor**. El programador solo utilizó el panel de chat y no escribió ni una sola línea de código en el editor. Esto demuestra el gran poder del desarrollo impulsado por IA, similar a cómo herramientas CLI como Claude Code podrían convertirse en una nueva forma de interacción ligera de codificación con IA.
> 
> **🔧 Detalles técnicos**: Los prompts y herramientas utilizados en esta base de código son **réplicas de las herramientas nativas oficiales de Cursor**, proporcionando una reproducción auténtica del flujo de trabajo original del Agente Cursor.

### Características

- 🚀 **Implementación de código abierto**: Implementación completa del flujo de trabajo central de Cursor Agent
- 🤖 **Integración de IA**: Integración predeterminada del modelo DeepSeek AI
- 🔧 **Configuración sencilla**: Configuración sencilla de variables de entorno
- 🌐 **Compatibilidad de API**: Soporte para modelos compatibles con la API de OpenAI
- 📦 **Portabilidad**: Ejecutable binario único
- 💡 **Educativo**: Ideal para aprender flujos de trabajo de agentes de IA

### 🎮 Ejemplo de uso

¡Consulta openCursor en acción! A continuación se muestra cómo crear un juego completo de Serpiente con un solo comando:

```bash
openCursor "写一个贪吃蛇游戏，使用HTML和JavaScript。包含完整的游戏控制、计分系统和游戏结束功能。让它具有响应式设计且视觉效果良好。"
```

Este comando generará un juego de Serpiente completo y jugable que incluye:
- ✅ Estructura HTML con canvas
- ✅ Lógica de juego en JavaScript
- ✅ Controles de teclado (WASD o teclas de flecha)
- ✅ Seguimiento de puntuación
- ✅ Detección de fin de juego
- ✅ Diseño responsivo
- ✅ Estilos modernos

¡El agente de IA creará todos los archivos necesarios y te proporcionará un juego completamente funcional que podrás ejecutar en tu navegador de inmediato!

### Inicio rápido

#### 1. Descarga e instalación

Descarga el binario `openCursor` y colócalo en el directorio bin de tu sistema:

```bash
# 下载二进制文件（请替换为实际下载地址）
wget https://github.com/your-username/openCursor/releases/latest/download/openCursor

# 添加执行权限
chmod +x openCursor

# 移动到系统 bin 目录
sudo cp openCursor /usr/local/bin/

# 现在可以在任意目录使用
openCursor --help
```

#### 2. Configuración

**Método 1: Configuración de variables de entorno**

Si usas zsh, añádelo al archivo `~/.zshrc`:
```bash
export OPENAI_API_KEY="你的-deepseek-api-密钥"
```

Si usas bash, añádelo al archivo `~/.bashrc`:
```bash
export OPENAI_API_KEY="你的-deepseek-api-密钥"
```

**Método 2: Configuración de modelo personalizado**

También puedes configurar otros modelos compatibles con la API de OpenAI:
```bash
export OPENAI_API_KEY="你的-api-密钥"
export MODEL="deepseek-chat"
export BASE_URL="https://api.deepseek.com/v1"
```

#### 3. Uso

```bash
# 基本用法
openCursor "你好，请介绍一下你自己"

# 编程助手
openCursor "写一个计算斐波那契数列的Python函数"

# 代码审查
openCursor "帮我审查这段代码，看看有什么改进建议"
```

### Cómo obtener la clave API de DeepSeek

1. Visita [Plataforma abierta de DeepSeek](https://platform.deepseek.com/)
2. Regístrate e inicia sesión en tu cuenta
3. Navega a la página de gestión de claves API
4. Crea una nueva clave API
5. Copia la clave y configúrala en tus variables de entorno

📖 **Para la documentación detallada de la API y ejemplos de uso, visita**: [Documentación de la API de DeepSeek](https://api-docs.deepseek.com/zh-cn/)

### Compilación desde el código fuente

#### Requisitos previos

- **Go 1.19+**: Asegúrate de tener Go 1.19 o una versión superior instalada
- **Git**: Para clonar el repositorio
- **Make**: Para utilizar el Makefile (opcional)

Verifica tu versión de Go:
```bash
go version
```

#### Clonación y compilación

```bash
# 克隆代码库
git clone https://github.com/your-username/openCursor.git
cd openCursor

# 下载依赖
go mod download

# 构建项目
go build -o openCursor

# 或者使用 Make
make build
```

#### Opciones de compilación

**Compilación estándar:**
```bash
go build -o openCursor
```

**Compilación optimizada (binario más pequeño):**
```bash
go build -ldflags="-s -w" -o openCursor
```

**Compilación en modo depuración:**
```bash
go build -gcflags="all=-N -l" -o openCursor-debug
```

#### Compilación multiplataforma

Compila para diferentes sistemas operativos y arquitecturas:

```bash
# Windows 64位
GOOS=windows GOARCH=amd64 go build -o openCursor.exe

# macOS 64位 (Intel)
GOOS=darwin GOARCH=amd64 go build -o openCursor-macos-intel

# macOS 64位 (Apple Silicon)
GOOS=darwin GOARCH=arm64 go build -o openCursor-macos-arm

# Linux 64位
GOOS=linux GOARCH=amd64 go build -o openCursor-linux

# Linux ARM64
GOOS=linux GOARCH=arm64 go build -o openCursor-linux-arm64
```

#### Uso del Makefile

El proyecto incluye un Makefile para tareas comunes:

```bash
# 构建项目
make build

# 为所有平台构建
make build-all

# 清理构建产物
make clean

# 运行测试
make test

# 安装到本地 bin 目录
make install
```

#### Verificación de la compilación

Tras compilar, verifica que el binario funcione correctamente:

```bash
# 检查版本和帮助信息
./openCursor --help

# 使用简单查询测试（需要 API 密钥）
export OPENAI_API_KEY="你的-api-密钥"
./openCursor "你好，测试消息"
```

#### Configuración para desarrollo

Configuración del entorno para tareas de desarrollo:

```bash
# 安装开发依赖
go mod download

# 使用 go run 运行（用于测试）
go run main.go "测试查询"

# 运行测试
go test ./...

# 格式化代码
go fmt ./...

# 检查问题
go vet ./...
```

### Estructura del proyecto

```
openCursor/
├── cmd/                 # 命令行界面
├── internal/            # 内部包
│   ├── client/         # AI 客户端实现
│   └── tools/          # 工具管理
├── main.go             # 应用程序入口
├── go.mod              # Go 模块定义
├── go.sum              # Go 模块校验和
├── Makefile            # 构建自动化
└── README.md           # 项目文档
```

### Contribuir

¡Damos la bienvenida a las contribuciones! No dudes en enviar issues y pull requests.

### Licencia

Licencia MIT
