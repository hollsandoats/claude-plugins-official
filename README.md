# Directorio de Plugins de Claude Code

Un directorio curado de plugins de alta calidad para Claude Code.

> **⚠️ Importante:** Asegúrate de confiar en un plugin antes de instalarlo, actualizarlo o usarlo. Anthropic no controla qué servidores MCP, archivos u otro software se incluyen en los plugins y no puede verificar que funcionarán como se espera ni que no cambiarán. Consulta la página de inicio de cada plugin para obtener más información.

## Estructura

- **`/plugins`** - Plugins internos desarrollados y mantenidos por Anthropic
- **`/external_plugins`** - Plugins de terceros de socios y la comunidad

## Instalación

Los plugins se pueden instalar directamente desde este marketplace a través del sistema de plugins de Claude Code.

Para instalar, ejecuta `/plugin install {nombre-del-plugin}@claude-plugins-official`

o busca el plugin en `/plugin > Discover`

## Contribuir

### Plugins Internos

Los plugins internos son desarrollados por miembros del equipo de Anthropic. Consulta `/plugins/example-plugin` para ver una implementación de referencia.

### Plugins Externos

Los socios externos pueden enviar plugins para su inclusión en el marketplace. Los plugins externos deben cumplir con los estándares de calidad y seguridad para su aprobación. Para enviar un nuevo plugin, usa el [formulario de envío del directorio de plugins](https://clau.de/plugin-directory-submission).

## Estructura de un Plugin

Cada plugin sigue una estructura estándar:

```
nombre-del-plugin/
├── .claude-plugin/
│   └── plugin.json      # Metadatos del plugin (obligatorio)
├── .mcp.json            # Configuración del servidor MCP (opcional)
├── commands/            # Comandos de barra (opcional)
├── agents/              # Definiciones de agentes (opcional)
├── skills/              # Definiciones de habilidades (opcional)
└── README.md            # Documentación
```

## Licencia

Consulta cada plugin vinculado para ver el archivo de LICENCIA correspondiente.

## Documentación

Para más información sobre el desarrollo de plugins de Claude Code, consulta la [documentación oficial](https://code.claude.com/docs/en/plugins).
