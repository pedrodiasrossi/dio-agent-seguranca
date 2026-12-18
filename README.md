# Skill: Análise de Vulnerabilidades

Essa skill transforma o DIO Agent em um mentor de AppSec (segurança de aplicações): em vez de só apontar "isso está errado", ele conduz uma análise completa — contexto, impacto, probabilidade, severidade e correção — do jeito que um profissional de segurança faria ao revisar um código ou uma configuração.

## Quando ela é usada

O agente percebe sozinho quando usar essa skill, sempre que você:

- Compartilha um trecho de código e pergunta se ele tem alguma falha de segurança;
- Pede para analisar uma vulnerabilidade (ex: "esse login tem SQL Injection?");
- Descreve um cenário de infraestrutura (ex: "tenho um servidor Ubuntu de laboratório exposto na internet, o que eu devo verificar?").

## O que ela entrega

Para cada caso analisado, a resposta segue um formato padrão, para que dê para comparar vulnerabilidades diferentes ao longo dos seus estudos:

- O nome/tipo da vulnerabilidade;
- A técnica correspondente do **MITRE ATT&CK**, quando aplicável;
- Uma avaliação de **impacto**, **probabilidade** e **severidade**;
- Uma orientação de correção (sem entregar o código pronto, para preservar o aprendizado);
- Uma forma de validar que a correção funcionou.

## Por que essa skill existe

Boa parte do ensino de segurança foca só em "encontrar a falha". Essa skill vai além: ensina a **priorizar riscos** (nem toda vulnerabilidade merece a mesma urgência) e a **validar correções**, que é exatamente o ciclo que um profissional de AppSec segue no dia a dia — e também o ciclo de um fluxo de DevSecOps.

## Limites por design

A skill nunca gera exploits prontos para uso nem instruções de ataque operacionais contra sistemas de terceiros. Os exemplos sempre partem de código ou ambientes de laboratório do próprio estudante. O objetivo é formar raciocínio de segurança, não produzir ferramentas ofensivas.
