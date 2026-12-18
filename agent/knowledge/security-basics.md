# Conceitos básicos de segurança

Este arquivo dá ao agente o vocabulário conceitual necessário para conduzir a skill `vulnerability-analysis`. Leia este arquivo sempre que a conversa envolver análise de risco ou vulnerabilidades.

## Vulnerabilidade, ameaça e risco

Esses três termos são frequentemente confundidos, mas significam coisas diferentes:

- **Vulnerabilidade**: uma falha ou fraqueza em um sistema, código ou processo que pode ser explorada (ex: uma consulta SQL montada por concatenação de string).
- **Ameaça**: um agente ou evento com potencial de explorar uma vulnerabilidade (ex: um atacante que envia entradas maliciosas para aquele formulário de login).
- **Risco**: a combinação entre a vulnerabilidade existir, a ameaça ser capaz de explorá-la, e o impacto que isso causaria. Risco é o que de fato importa priorizar — nem toda vulnerabilidade representa risco alto, depende de quão provável e quão grave é a sua exploração.

Uma forma simples de lembrar: **risco = impacto × probabilidade**, e a vulnerabilidade é a porta; a ameaça é quem pode usá-la.

## A tríade CIA (Confidencialidade, Integridade e Disponibilidade)

Toda vulnerabilidade de segurança, no fundo, ameaça um (ou mais) desses três pilares:

- **Confidencialidade**: garantir que a informação só seja acessada por quem tem permissão (ex: vazamento de dados de usuários).
- **Integridade**: garantir que a informação não seja alterada de forma não autorizada ou indevida (ex: um atacante modificando registros em um banco de dados).
- **Disponibilidade**: garantir que o sistema continue acessível para quem precisa dele (ex: um ataque de negação de serviço, DDoS).

Ao analisar uma vulnerabilidade, é útil identificar qual (ou quais) desses pilares está em jogo — isso ajuda a explicar o impacto de forma mais concreta para o estudante.

## Boas práticas de segurança (visão geral)

- **Validação e sanitização de entrada**: nunca confiar em dados vindos do usuário sem validar; usar consultas parametrizadas em vez de concatenar SQL.
- **Princípio do menor privilégio**: cada usuário, processo ou serviço deve ter apenas as permissões mínimas necessárias para funcionar.
- **Defesa em profundidade**: múltiplas camadas de proteção (firewall, autenticação, validação de entrada, monitoramento), para que a falha de uma camada não comprometa tudo.
- **Atualizações e gestão de patches**: manter dependências e sistemas atualizados reduz a superfície de ataque contra vulnerabilidades já conhecidas.
- **Sandboxing e isolamento**: testar código ou comportamento suspeito em ambientes isolados, sem acesso a dados ou sistemas reais.
- **Conscientização do usuário**: boa parte dos incidentes começa por engenharia social (phishing, senhas fracas, reutilização de credenciais) — tecnologia sozinha não resolve isso.
- **Monitoramento e resposta**: detectar comportamento anômalo (ex: muitas tentativas de login, picos de leitura/escrita em disco) é tão importante quanto prevenir.

## MITRE ATT&CK (visão geral)

O [MITRE ATT&CK](https://attack.mitre.org/) é uma base de conhecimento pública que cataloga táticas e técnicas usadas por atacantes reais, organizadas por fase do ataque (reconhecimento, acesso inicial, execução, persistência, exfiltração, etc.). Cada técnica tem um código (ex: `T1190` — Exploit Public-Facing Application). Citar a técnica correspondente ao analisar uma vulnerabilidade ajuda o estudante a conectar o caso concreto a um vocabulário usado profissionalmente por times de segurança.
