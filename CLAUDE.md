# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Estado atual

Repositório em estágio de scaffold. Cada subpasta (`canva/`, `gmail/`, `google-calendar/`, `hostinger/`) contém apenas um `.gitkeep` — ainda não há código, build, testes, lint ou dependências configuradas. Ao adicionar o primeiro servidor MCP numa subpasta, remova o `.gitkeep` e registre aqui os comandos de build/teste/lint do stack escolhido.

## Escopo

Cada subpasta é um **servidor MCP independente** para integrar com Claude Code:

- `canva/` — design e criação visual
- `gmail/` — e-mail e comunicação
- `google-calendar/` — agenda e eventos
- `hostinger/` — gestão de hosting

Trate cada subpasta como um projeto isolado (manifestos, dependências e testes próprios). Não compartilhe build global entre elas a menos que surja necessidade explícita.

## Convenções

- Mensagens de commit e documentação em **português**.
- Autor/contexto: Anderson Muller — DICON Contabilidade.
