ï»¿# Shaders ê¢â¬â efeitos WebGPU para sites (espelho + guia ARCKHÉ)

[![Sites com Shaders](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

Shaders êÂ© uma biblioteca gratuita e de cêÂ³digo aberto (licenêÂ§a MIT) com mais de 200 efeitos visuais para pêÂ¡ginas web. Ela serve para quem faz sites, landing pages e apps e quer um fundo animado, um brilho ou uma distorêÂ§êÂ£o sem escrever cêÂ³digo de placa de vêÂ­deo. Cada efeito êÂ© um componente: vocêÂª empilha camadas e a placa de vêÂ­deo do visitante desenha tudo em tempo real, pela tecnologia WebGPU. Para usar, basta instalar o pacote `shaders` (React, Vue, Svelte, Solid ou JavaScript puro) e abrir num navegador com WebGPU.

## ê°Å¸ââ Guia de uso

Guia completo (demo ao vivo + passo a passo + cuidados): **https://linnoff88-dev.github.io/arckhe-/guia/**

## InêÂ­cio rêÂ¡pido

```bash
npm install shaders
```

```jsx
import { Shader, LinearGradient, CursorTrail } from 'arckhe-shaders/react'

<Shader className="w-full h-64" disableTelemetry>
  <LinearGradient colorA="#0c0c10" colorB="#E2A23B" />
  <CursorTrail />
</Shader>
```

## Antes de usar

- Nem todo navegador tem WebGPU: deixe um fundo estêÂ¡tico no lugar.
- A telemetria vem ligada (cerca de 5% das visitas mandam dados de desempenho para o shaders.com): use `disableTelemetry`.
- Editor visual, CLI conectada e MCP pedem conta no shaders.com; presets prontos e seêÂ§êÂµes de site sêÂ£o do plano Pro.

## CrêÂ©ditos

Este repositêÂ³rio êÂ© um **espelho** de [shader-effects-inc/shaders](https://github.com/shader-effects-inc/shaders) (êÂ© Shader Effects, Inc., licenêÂ§a MIT), com o guia do ARCKHÉ na pasta `guia/`. O README original estêÂ¡ em [README.upstream.md](README.upstream.md). Os workflows de release e teste do autor foram removidos do espelho; ficou sêÂ³ o deploy do GitHub Pages.

---

[ARCKHÉ AI](https://ARCKHÉ AI)

---

Projeto  - ARCKHÉe