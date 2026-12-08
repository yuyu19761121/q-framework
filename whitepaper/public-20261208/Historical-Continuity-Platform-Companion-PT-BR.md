# HAVEFUN Q-Framework × Temporal Möbius

## Compêndio histórico e pesquisa de plataformas | RC1–RC4.5, Möbius e macOS

**Edição pública de pesquisa sem dados confidenciais | 2026-12-08 | HAVEFUN Research & Engineering**

Este compêndio oferece acesso em seis idiomas aos resultados das publicações históricas e pesquisas posteriores. Não é uma tradução literal de cada manuscrito. Os documentos originais permanecem arquivados; detalhes restritos de edições anteriores não são republicados segundo a política BlackBox vigente.

> Limite de divulgação: esta edição apresenta resultados observáveis, classe de hardware, carga de trabalho, conclusão, tempo e limitações. Implementações proprietárias, parâmetros de controle, detalhes de proteção e verificação de estado, mídias privadas e registros originais permanecem restritos. Não é um manual de reprodução do runtime proprietário nem uma garantia de desempenho.

## 1｜Posicionamento da pesquisa

Q-Framework investiga a viabilidade de cargas de IA, eficiência de recursos e continuidade computacional sem aumentar a memória física da GPU. QmRNA, QVRAM, QSTATIC, QSTATE, QFREEZE, QRebirth, QAnswer e Temporal Möbius são nomes de capacidades de pesquisa. Professional prioriza computação nativa e entrega confiável; Turbo X1, X2 e X3 exploram compromissos mensuráveis entre velocidade e qualidade. Software não aumenta memória física, largura de banda ou capacidade aritmética.

## 2｜Guia das publicações históricas

RC1–RC3 são visões públicas iniciais da computação heterogênea (os Markdown existentes de um mesmo idioma são idênticos; os PDFs por versão permanecem arquivados). RC4.3 separa resultados H3 de uma GPU e de várias GPUs: a entrega segmentada de 15 segundos em uma RTX 2080 Ti ampliada teve nove eventos CUDA OOM seguidos de novas tentativas; outro vídeo 1080p de cinco segundos e 120 quadros usou segmentos nativos de alta resolução, recortados sem ampliação, em 1h39min16s e zero CUDA OOM registrado. Quatro GPUs independentes e edição por CPU entregaram um vídeo 480p de 15 segundos em 14min37s de ponta a ponta, não uma amostragem única nem uma GPU com VRAM combinada. RC4.4 é uma revisão de observações OOM em alta resolução, não prova de mídia final. RC4.5 apresenta a visão do inventor e resultados 4K nativos; evidências posteriores distinguem clipes mínimos de engenharia e vídeos longos.

## 3｜Temporal Möbius e recuperação entre GPUs

A pesquisa Temporal Möbius obteve resultados numéricos entre dispositivos em escopo limitado, produção com múltiplas GPUs e recuperação de H3 nativo após interrupção real de energia. A execução nativa foi retomada após a recuperação; uma comparação controlada separada de continuidade correspondeu à referência. Experimentos distintos não formam uma única tarefa concluída. Recuperação automática entre quaisquer dispositivos, modelos e falhas e uma rede computacional autônoma geral global permanecem objetivos de pesquisa.

## 4｜Pesquisa nativa no Mac e situação do produto

Apple Silicon e Macs Intel exigem adaptações distintas. Trabalhos anteriores em M1 de 16 GB e M2 de 8 GB concluíram, cada um, vídeo H3 nativo de engenharia 480p/15 segundos com áudio. Usaram uma receita LoRA anterior de quatro etapas, não o fluxo Q Windows R10 de oito etapas. Ambos passaram em teste numérico limitado com pesos reais do mesmo componente candidato Metal nativo ARM64; computação matricial completa, FFN, integração Q e aceleração de ponta a ponta não estão verificadas. DMG Mac, integração Intel, assinatura confiável, notarização e validação integral continuam em desenvolvimento. Um estudo separado no M2 de 8 GB concluiu uma pergunta simples com Qwen2.5-14B quantizado; não garante contexto longo, modelos gerais nem velocidade.

## 5｜Comercialização e plataformas

A pesquisa inicial de instalação Windows concluiu 1.000 transações controladas de instalação/desinstalação, não 1.000 renderizações GPU. Os sucessos GOLD e C5 se limitam a cargas reais especificadas. Em 8 de dezembro de 2026, o instalador beta público Windows R10 está disponível para download, sem assinatura Authenticode; a ativação por convite compartilhado de 14 dias aguarda implantação. Licenças dos modelos, elegibilidade regional, máquinas limpas dos clientes e validação de todos os modos são requisitos separados. O macOS usa implementação nativa com contrato de produto Q compartilhado, não uma cópia do runtime Windows.

## 6｜Evidências e avaliação adicional

É necessário distinguir entrega efetiva de mídia, regressão limitada de módulos, execução instalada mas incompleta e objetivos futuros. Avalie primeiro a conclusão, depois tempo, qualidade, taxa de falhas e recuperabilidade. Testes externos devem conferir hardware, licenças dos modelos e condições de saída. Smoke tests, sucessos isolados e roteiros não são garantias universais. Evidências proprietárias completas permanecem com acesso controlado; revisões externas usam resultados aprovados e desidentificados.

## Fontes públicas e leitura adicional

- [RC4.3](../Q-Framework-v1.0-RC4.3-EN.md)
- [RC4.4](../Q-Framework-v1.0-RC4.4-ZH-TW-REVIEW.md)
- [RC4.5](../Q-Framework-v1.0-RC4.5-ZH-TW.md)
- [Public evidence ledger](../../docs/claim-ledger.md)
- [BlackBox disclosure policy](../../docs/blackbox-disclosure-policy.md)
- [Windows beta application](../../docs/windows-beta-application.md)

**HAVEFUN Q-Framework × Temporal Möbius — Beyond OOM. Beyond Hardware. Beyond Boundaries.**
