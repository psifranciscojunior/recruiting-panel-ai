<p align="center"><b>Português</b> · <a href="README.en.md">English</a></p>

# Painel de Vagas + assistente J

<img src="https://img.shields.io/badge/tipo-estudo_de_caso-a371f7?style=flat-square&labelColor=0d1117" alt="tipo: estudo de caso">

> [!NOTE]
> Este repositório é um estudo de caso. O código pertence à organização onde foi desenvolvido; aqui estão escopo, arquitetura e aprendizados, com dados fictícios.

## O problema

Gestores e RH acompanhavam as vagas em planilhas espalhadas, e as dúvidas sobre o processo chegavam uma a uma ao RH.

## A solução

- Painel web único sobre a base de vagas: status, registros e desempenho por unidade
- Perfis de acesso (gestor e administrador) e relatório semanal automático
- **Shortlist com IA**: sugere critérios e perguntas de entrevista a partir da vaga; o recrutador revisa antes de usar
- **Assistente J**: responde dúvidas sobre a ferramenta a partir de um FAQ

## Como funciona

```mermaid
flowchart LR
  A[(Planilha base)] --> B[Apps Script]
  B --> C[Painel web]
  C --> D{{Gestor / RH}}
  B --> E[Anonimização]
  E --> F[LLM: Gemini / OpenAI]
  F --> G[Critérios + perguntas]
  C --> H[Assistente J]
  H --> I[(FAQ)]
```

## Resultados

- Dúvidas e orientações centralizadas num só lugar
- Mais autonomia para consultar informações
- Menos atendimentos individuais para dúvidas recorrentes
- Respostas padronizadas e acesso mais ágil

## Privacidade e LGPD

Dados pessoais são removidos antes de qualquer chamada à IA. O acesso é controlado por perfil, e cada gestor vê só a própria unidade. Credenciais nunca ficam no código.

## Telas (dados fictícios)

<img src="docs/01-painel.png" width="100%" alt="Visão geral das vagas por unidade">

<sub>Visão geral das vagas por unidade</sub>

<img src="docs/02-shortlist.png" width="100%" alt="Shortlist com critérios e perguntas sugeridos pela IA">

<sub>Shortlist com critérios e perguntas sugeridos pela IA</sub>

<img src="docs/03-assistente-j.png" width="100%" alt="Assistente J respondendo dúvidas pelo FAQ">

<sub>Assistente J respondendo dúvidas pelo FAQ</sub>

## Stack

`Google Apps Script` · `Google Sheets` · `HTML/CSS/JS` · `Gemini API` · `OpenAI API`
