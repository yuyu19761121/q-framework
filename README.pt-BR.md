# Q-Framework × Temporal Möbius

**Idiomas:** [English](README.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Português (Brasil)** · [Español](README.es.md)

## Beta gratuito de 14 dias no Windows — inscrições

Solicite acesso por e-mail: [luciferlai1976@gmail.com](mailto:luciferlai1976@gmail.com?subject=HAVEFUN%20Q%20Series%20Windows%20Beta%20Application). Os códigos de convite serão enviados de forma privada pelo responsável pelo projeto após aprovação; não serão publicados no GitHub. O instalador R10 está disponível no site oficial; a ativação por convite ainda aguarda implantação. [Inscrição e situação do lançamento](docs/windows-beta-application.md#português-brasil).

**[Baixar o EXE do Windows R10](https://studio.havefun.buzz/customer-live/downloads/windows/r10/HAVEFUN-Q-Setup-Windows-x64-RC5-R10.exe)** · [Central oficial de downloads](https://studio.havefun.buzz/customer-live/downloads/index.html) · [Guia em PDF (chinês tradicional)](docs/downloads/HAVEFUN_Q_Series_Windows_R10_User_Guide_zh-TW.pdf)

## Publicações técnicas recentes — seis idiomas

[**Biblioteca de documentos técnicos**](whitepaper/README.md) — RC4/RC5, DEV13 C4/C5 revisado e o compêndio histórico, Möbius e Mac. Publicações históricas preservadas; revisões internas não publicadas.

- [RC4 / RC5 | Da regressão de engenharia à entrega completa de vídeo](whitepaper/public-20261208/RC4-RC5-Public-PT-BR.md) · [PDF](whitepaper/public-20261208/RC4-RC5-Public-PT-BR.pdf)
- [DEV13 C4 / C5 | Evidências de continuidade computacional, desempenho e qualidade](whitepaper/public-20261208/DEV13-C4-C5-Public-r2-PT-BR.md) · [PDF](whitepaper/public-20261208/DEV13-C4-C5-Public-r2-PT-BR.pdf)
- [Compêndio histórico e pesquisa de plataformas | RC1–RC4.5, Möbius e macOS](whitepaper/public-20261208/Historical-Continuity-Platform-Companion-PT-BR.md) · [PDF](whitepaper/public-20261208/Historical-Continuity-Platform-Companion-PT-BR.pdf)


**Resultados H3 com uma GPU · Produção com quatro GPUs · Rede neural de supercomputação heterogênea**

O Q-Framework da HAVEFUN **não é apenas um sistema multi-GPU**. Testes reais de geração nativa de vídeo MiniMax H3 **foram concluídos em uma única RTX 2080 Ti com memória expandida para 22 GB**. O controle de execução com pouca memória do QmRNA, a continuidade do estado computacional e o agendamento do Temporal Möbius investigam tanto *se uma tarefa pode ser concluída* quanto *como coordenar recursos heterogêneos para executá-la*.

### Resultados demonstrados

- **Vídeo H3 final de classe 1080p com uma única placa:** 10 de 10 segmentos nativos de alta resolução e um filme final de cinco segundos em 1080×1920 verificado, produzido em uma RTX 2080 Ti expandida para 22 GB; sem CUDA OOM registrados nessa execução e sem upscaling.
- **Viabilidade do QmRNA em uma GPU:** na A1 (RTX 2080 Ti com 22.528 MiB), um teste H3 com condições equivalentes, 36 quadros e 10 etapas, foi concluído e produziu um MP4 usando QmRNA Pre-step Guard. A rota de referência sem proteção acionou **PRE-OOM** na primeira etapa e não entregou o MP4 esperado do worker único. PRE-OOM não é uma exceção CUDA de falta de memória.
- **Vídeo H3 real com uma GPU:** os Jobs **#370 e #371** produziram clipes H3 nativos na A0. O Job **#365** utilizou **uma única GPU A0** para gerar sequencialmente dez segmentos de 36 quadros e montar um vídeo completo de **15 segundos e 360 quadros**. A execução levou **3 h 12 min 08 s**; ocorreram **nove eventos CUDA OOM**, após os quais os segmentos afetados foram reenviados. Não foi uma única passagem nativa de 360 quadros nem uma execução livre de OOM.
- **Produção rápida com quatro GPUs:** o Job **#361** entregou um vídeo de **15 segundos, 360 quadros, 480×832 e 24 fps** em **14 min 37 s**, usando quatro RTX 2080 Ti independentes e edição por CPU.
- **Pesquisa controlada de reprodutibilidade:** ensaios delimitados de consistência foram realizados; os parâmetros internos e métodos de verificação não são divulgados.
- **Pesquisa com Windows e Mac:** resultados verificáveis independentes em divisão de tarefas matemáticas, respostas de modelos e testes delimitados de treinamento de pesos.

**26 de outubro de 2026 — resultado de classe 1080p verificado com uma única GPU:** uma **RTX 2080 Ti com memória expandida para 22 GB** concluiu **10/10 segmentos RS H3 nativos em 1088×1920** e montou um MP4 final de **1080×1920, 5 segundos, 120 quadros e 24 fps**, com **zero eventos CUDA OOM registrados** e **sem upscaling**. A execução completa levou **1 h 39 min 16 s**; cinco segundos são a duração de reprodução, não o tempo de geração. Os registros de RS nativos e a integridade do filme final foram verificados; a revisão da qualidade visual pelo titular está pendente. O relato comparativo separado de OOM no H3 sem assistência Q ainda aguarda correspondência com o registro original do erro. [Evidências](docs/claim-ledger.md).

### Roteiro de computação heterogênea multinó

[Arquitetura pública e roteiro de oito dispositivos em fases](site/multi-node.html) · [Plano de engenharia](docs/multi-node-roadmap.md) · [Captura da arquitetura](assets/multi-node-plan.png).

**A entrega de vídeo com quatro GPUs foi verificada; quatro dispositivos macOS Brain e quatro hosts Windows Worker são uma meta, não uma demonstração já concluída com oito hosts.**

### Galeria pública de imagens (ZH / EN / JA)

[**Abrir a galeria com nove imagens**](docs/visual-gallery.md): cartazes de colaboração, diagramas da arquitetura completa e comparações de operação com uma GPU e múltiplas GPUs em chinês tradicional, inglês e japonês. As imagens são ilustrativas; resultados validados e recursos planejados são identificados separadamente. **A galeria gráfica ainda não possui versões ES/PT-BR.**

### Documentos técnicos completos RC4.3

| Idioma | Markdown | PDF |
|---|---|---|
| **Português (Brasil)** | [Documento técnico completo](whitepaper/Q-Framework-v1.0-RC4.3-PT-BR.md) | [PDF](whitepaper/Q-Framework-v1.0-RC4.3-PT-BR.pdf) |
| Español | [Libro blanco completo](whitepaper/Q-Framework-v1.0-RC4.3-ES.md) | [PDF](whitepaper/Q-Framework-v1.0-RC4.3-ES.pdf) |
| English | [Full whitepaper](whitepaper/Q-Framework-v1.0-RC4.3-EN.md) | [PDF](whitepaper/Q-Framework-v1.0-RC4.3-EN.pdf) |
| 繁體中文 | [技術白皮書](whitepaper/Q-Framework-v1.0-RC4.3-ZH-TW.md) | [PDF](whitepaper/Q-Framework-v1.0-RC4.3-ZH-TW.pdf) |
| 日本語 | [技術白書](whitepaper/Q-Framework-v1.0-RC4.3-JA.md) | [PDF](whitepaper/Q-Framework-v1.0-RC4.3-JA.pdf) |

As versões anteriores RC1–RC3 continuam disponíveis em [whitepaper/](whitepaper/).

**Objetivo de pesquisa de longo prazo:** uma rede neural de supercomputação heterogênea com nós adaptativos e computação verificável. A retomada nativa universal entre gerações de GPU e a superioridade sobre H100/H200 em condições rigorosamente equivalentes **ainda não foram demonstradas**.

[Registro público de resultados](docs/claim-ledger.md) · [Rotas de execução validadas](docs/validated-execution-paths.md) · [Arquitetura](docs/architecture.md)

### Divulgação BlackBox e evidências legíveis por IA

Somente **resumos de resultados aprovados e suas limitações de medição** são públicos. O código-fonte proprietário de QmRNA/QVRAM/Temporal Möbius, a integração nativa com modelos, os formatos de estado, os algoritmos de decisão, os prompts privados, as mídias de clientes e os logs completos de execução **não fazem parte deste repositório**.

- [Evidências públicas legíveis por máquina (JSON)](evidence/claims-public-rc4.3.json)
- [Política de divulgação BlackBox](docs/blackbox-disclosure-policy.md)
- [Comunicação responsável de segurança](SECURITY.md)

A avaliação independente por IA deve distinguir execuções confirmadas, comparações controladas, relatos do titular aguardando verificação primária e metas futuras de pesquisa. Não é necessário acesso à implementação privada para avaliar as evidências públicas.

**Q-Framework — Connecting Compute. Extending Possibility.**
