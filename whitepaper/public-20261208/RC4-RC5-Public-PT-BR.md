# HAVEFUN Q-Framework × Temporal Möbius

## RC4 / RC5 | Da regressão de engenharia à entrega completa de vídeo

**Edição pública de pesquisa sem dados confidenciais | 2026-12-08 | HAVEFUN Research & Engineering**

Adaptação pública orientada a resultados da revisão interna RC4/RC5 de 3 de dezembro de 2026. O PDF original de engenharia permanece privado. RC4 e RC5 aqui são candidatos à comercialização no Windows, distintos das publicações de pesquisa RC4.3, RC4.4 e RC4.5 de outubro.

> Limite de divulgação: esta edição apresenta resultados observáveis, classe de hardware, carga de trabalho, conclusão, tempo e limitações. Implementações proprietárias, parâmetros de controle, detalhes de proteção e verificação de estado, mídias privadas e registros originais permanecem restritos. Não é um manual de reprodução do runtime proprietário nem uma garantia de desempenho.

## 1｜Posicionamento da pesquisa

Q-Framework investiga a viabilidade de cargas de IA, eficiência de recursos e continuidade computacional sem aumentar a memória física da GPU. QmRNA, QVRAM, QSTATIC, QSTATE, QFREEZE, QRebirth, QAnswer e Temporal Möbius são nomes de capacidades de pesquisa. Professional prioriza computação nativa e entrega confiável; Turbo X1, X2 e X3 exploram compromissos mensuráveis entre velocidade e qualidade. Software não aumenta memória física, largura de banda ou capacidade aritmética.

## 2｜Comparação histórica de vídeos com oito etapas

O estudo histórico de 28–29 de novembro de 2026 utilizou vídeo vertical 480p, 15 segundos, 24fps. Os tempos nativos de oito etapas abaixo usam No Q R3 (com LowVRAM) como referência. As razões comparam tempos nativos, sem garantir desempenho de ponta a ponta ou qualidade perceptiva equivalente.

| Item | Tempo nativo (s) | Razão de tempo |
| --- | ---: | ---: |
| No Q R3 | 3668.612 | Referência |
| Turbo X1 | 1884.035 | 1.95× |
| Turbo X2 | 1277.996 | 2.87× |
| Turbo X3 | 1206.149 | 3.04× |

Um estudo separado de quatro etapas concluiu trabalhos de vídeo especificados com No Q + LowVRAM e Turbo X3 em 2295,946 e 922,844 segundos, respectivamente (razão aproximada de 2,49), em placas físicas distintas da mesma classe. A comparação histórica não simultânea não deve ser combinada com os resultados de oito etapas nem atribuída causalmente a um único algoritmo.

## 3｜Referência física Windows DEV13 GOLD

A referência física Windows de 3 de dezembro de 2026 usou uma RTX 2080 Ti com memória ampliada (aproximadamente 22 GB de VRAM, não o modelo original de 11 GB). A tabela mostra tarefas H3 audiovisuais concluídas, tempos nativos e especificações de entrega; não constitui garantia para todos os dispositivos e modos.

| Item | Saída entregue | Tempo nativo (s) | Resultado limitado |
| --- | --- | ---: | --- |
| Professional 480p | 468×832 / 48f / 2s | 488.781 | Concluído; sem OOM registrado |
| Professional 1080p | 1080×1920 / 48f / 2s | 3033.625 | Concluído; sem OOM registrado |
| Professional 4K | 2160×3840 / 5f / ~0.21s | 1164.188 | Concluído; sem OOM registrado |
| Professional 4K Rebirth | 2160×3840 / 5f / ~0.21s | 1752.140 | Concluído após recuperação de OOM controlado |
| Turbo X3 | 468×832 / 360f / 15s | 1174.562 | Concluído; sem OOM registrado |

Os dois resultados 4K de cinco quadros são demonstrações nativas de engenharia em alta resolução, não vídeos 4K longos nem ampliações de baixa resolução. A integridade estrutural da mídia é distinta da avaliação humana de qualidade.

## 4｜Regressão RC4/RC5

RC4 passou na regressão limitada de módulos, mas falhou na aceitação de desempenho do vídeo curto 480p e foi interrompido de forma controlada sem vídeo completo. RC5 foi corrigido dentro da arquitetura existente e concluiu vídeos H3 nativos com áudio de 2 e 15 segundos; nenhum registrou CUDA OOM. O RC5 de 15 segundos levou 4,094 segundos a mais (aproximadamente +0,35%) que a receita GOLD correspondente; os resultados não são idênticos bit a bit. É uma correção de escopo limitado, não aceleração geral em todas as GPUs.

| Item | Saída entregue | Tempo nativo (s) | Resultado limitado |
| --- | --- | ---: | --- |
| C5 480p 2 segundos | 468×832 / 48f / 2s | 225.891 | Concluído; sem OOM registrado |
| C5 480p 15 segundos | 468×832 / 360f / 15s | 1178.656 | Concluído; sem OOM registrado |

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
