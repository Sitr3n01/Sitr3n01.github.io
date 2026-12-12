---
enderecos_antigos: ia-local-server, local-ai-provider
ordem: 2
kanji: 知
sakura: koeda
categoria: Sistemas e IA local
titulo: Local AI
card: Plataforma de IA local para Windows: servidor de inferência em Go e aplicativo desktop em Rust para chat, agentes de código e memória com consentimento.
tags: IA local · Go · Rust · ACP · MCP
papel: Projeto pessoal · arquitetura, integração e desenvolvimento
periodo: 2026
status: App 1.2.0 · servidor v2 canary
stack: Go, Rust, Tauri 2, llama.cpp, SQLite, Model Context Protocol, Agent Client Protocol, Windows API, PowerShell, AMD ROCm, GitHub Actions, CodeQL
repo: https://github.com/Sitr3n01/Local_AI
---

Uma plataforma local para Windows que reúne modelos de IA, chat e agentes de programação em um único aplicativo. O servidor de inferência em Go gerencia acesso, recursos e execução dos modelos; o aplicativo desktop em Rust e Tauri oferece a experiência de uso, integra os agentes e mantém a memória pessoal sob controle do usuário.

## O desafio

Usar um modelo local com ferramentas de programação vai além de trocar a URL de uma API. É preciso controlar credenciais, limitar o consumo de memória, adaptar protocolos e lidar com cancelamentos e falhas. Ao mesmo tempo, chat e agentes precisam dividir a GPU sem competir por ela, e o acesso a informações pessoais deve ser explícito.

## A solução

- **Servidor de inferência.** Uma camada em Go à frente de llama.cpp e llama-swap, com autenticação, validação de requisições, streaming, fila FIFO e controle de admissão por RAM, memória virtual e VRAM.
- **Aplicativo desktop.** Chat integrado ao Llama Chat e agentes de programação (OpenCode, Claude Agent e Codex) pelo Agent Client Protocol. Seleção de modelo, contexto e permissões em uma interface coesa, com um painel de telemetria e gerenciamento pela bandeja do Windows.
- **Uma GPU, uma vaga.** Chat e agente compartilham a fila por ordem de chegada. Quando os recursos não comportam a solicitação, o servidor recusa antes de carregar o modelo ou oferece um contexto menor.
- **Memória pessoal com consentimento.** SQLite e busca FTS5 armazenam perfil, projetos e memórias localmente. A ponte MCP é somente leitura e exige uma autorização a cada consulta, com registro de auditoria.
- **Privacidade por padrão.** Conexões restritas a loopback e nenhuma alternativa na nuvem: código, conversas e credenciais permanecem na máquina. A pesquisa na web do chat é opcional e vem desligada.
- **Compatibilidade por contrato.** APIs OpenAI Chat Completions, Responses e Anthropic Messages; capacidades de cada modelo, como ferramentas, imagens e saída estruturada, só são disponibilizadas conforme as evidências de qualificação.

## Em números

- **18,2 ms** de overhead p95 no edge, contra um limite de 50 ms
- **12/12** fatos recuperados até 1 milhão de tokens no perfil experimental Qwen 4, com GPU de 16 GB
- **35 tok/s** de geração do Qwen 4 UD-IQ1_M em contexto de 128k, com offload para CPU
- **915** testes e subtestes Go documentados em 12/12/2026
- **592** testes Rust, incluindo motores e permissões com LLM simulado
- **22/28** verificações concluídas com sucesso na rodada real de 08/12 (6 inconclusivas, nenhuma falha observada)

## Por dentro

Separei a inferência e o controle de recursos do aplicativo e dos agentes, que continuam responsáveis pelo contexto, execução de ferramentas e fluxo de conversa. O servidor supervisiona processos locais e oferece telemetria; o app compartilha uma única vaga de GPU e controla as permissões de cada sessão.

- **Segurança por projeto.** Credenciais distintas no Windows Credential Manager, remoção de credenciais do cliente antes do runtime, logs de metadados, limites de payload e falhas fechadas. Os modelos passam por um processo de promoção com hashes, proveniência, contratos e medições de recursos.
- **Arquitetura modular.** Componentes Go para edge, supervisão, monitoramento e MCP; workspace Rust para arbitragem, cliente do servidor, memória, motores ACP e interface Tauri.
- **Qualidade e distribuição.** Testes automatizados, race detector, análise estática, CodeQL, verificação de dependências e segredos. Releases do servidor com SBOM e SHA-256; instalador do app com checksums e atestação de proveniência.
- **Aprendizado documentado.** O protótipo inicial registrou uma credencial em logs locais; publiquei um [relatório de incidente](https://github.com/Sitr3n01/Local_AI/blob/main/server/incident-reports/2026-07-20-panel-zstd-credential-exposure.md) e transformei a proteção em invariante testado. As decisões e riscos residuais estão no [modelo de ameaças](https://github.com/Sitr3n01/Local_AI/blob/main/server/docs/THREAT_MODEL.md).

## Evidências e status

A [release 1.2.0 do aplicativo](https://github.com/Sitr3n01/Local_AI/releases/tag/app-v1.2.0) está publicada. O servidor v2 funciona no ambiente canary da máquina de referência (Ryzen 7 7700X, RX 9070 XT de 16 GB e 32 GB de RAM), mas a qualificação formal de produção continua pendente. A rodada real completa precisa ser repetida no runtime adotado em dezembro; o contexto de 1 milhão de tokens é experimental, não uma garantia de qualidade em qualquer tarefa.

A apresentação mostra o app 1.2.0 aberto no modo de demonstração, com dados de exemplo: as respostas vêm de um servidor de teste, sem carregar um modelo na GPU. Os benchmarks e testes têm suas metodologias, datas e limitações no [índice de evidências](https://github.com/Sitr3n01/Local_AI/blob/main/docs/EVIDENCE.md). O desenvolvimento é assistido por IA, com decisões de arquitetura e requisitos definidos por mim, revisão das alterações e validação por testes e evidências.
