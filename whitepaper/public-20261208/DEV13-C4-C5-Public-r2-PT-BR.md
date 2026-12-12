# HAVEFUN Q-Framework × Temporal Möbius

## DEV13 C4 / C5 | Evidências de continuidade computacional, desempenho e qualidade

**Edição pública de pesquisa sem dados confidenciais | 2026-12-08 | HAVEFUN Research & Engineering**

Adaptação pública da segunda revisão interna DEV13 C4/C5 de 3 de dezembro de 2026, complementando o histórico RC4/RC5 com qualidade, recuperação e limites das evidências. C4 e C5 são aliases documentais de RC4 e RC5 da comercialização, não novos experimentos independentes.

> Limite de divulgação: esta edição apresenta resultados observáveis, classe de hardware, carga de trabalho, conclusão, tempo e limitações. Implementações proprietárias, parâmetros de controle, detalhes de proteção e verificação de estado, mídias privadas e registros originais permanecem restritos. Não é um manual de reprodução do runtime proprietário nem uma garantia de desempenho.

## 1｜Posicionamento da pesquisa

Q-Framework investiga a viabilidade de cargas de IA, eficiência de recursos e continuidade computacional sem aumentar a memória física da GPU. QmRNA, QVRAM, QSTATIC, QSTATE, QFREEZE, QRebirth, QAnswer e Temporal Möbius são nomes de capacidades de pesquisa. Professional prioriza computação nativa e entrega confiável; Turbo X1, X2 e X3 exploram compromissos mensuráveis entre velocidade e qualidade. Software não aumenta memória física, largura de banda ou capacidade aritmética.

## 1.1 | Compra de estações de trabalho de IA: VRAM de reserva não se soma automaticamente (suplemento de 2026-12-12)

Ao considerar a RTX PRO 6000 Blackwell (96 GB GDDR7 ECC) ou GPUs superiores, empresas devem distinguir memória instalada, memória acessível a uma tarefa e capacidade de contingência. Capacidade, largura de banda e ECC são valiosos, mas não garantem ausência de OOM (falta de memória).

Uma GPU ativa de 96 GB e outra dedicada à reserva totalizam 192 GB instalados; se o modelo precisa residir integralmente em uma placa, o limite continua sendo a memória disponível dessa placa. Quatro GPUs independentes de 96 GB somam 384 GB, mas não disponibilizam automaticamente 384 GB a uma tarefa. Um modelo hipotético com 120 GB de pesos não cabe integralmente em uma placa de 96 GB; alternar para uma reserva idêntica não resolve a falta de capacidade. Além dos pesos, há tensores intermediários, cache KV quando aplicável e áreas de trabalho. Um pico de alocação pode causar OOM. Time slicing compartilha tempo, não agrega VRAM; as réplicas com time slicing do NVIDIA GPU Operator não isolam memória ou falhas. Paralelismo de tensores ou pipeline, particionamento, quantização e offload para CPU/SSD são técnicas distintas, com custos de comunicação, largura de banda, latência ou qualidade.

### Q Series: Aproveite mais cada nível de hardware

A Q Series não é uma solução apenas para GPUs de entrada nem pretende substituir GPUs de alto desempenho. É uma camada de software de colaboração que pode ser usada em conjunto com GPUs de entrada, estações de trabalho profissionais e clusters empresariais.

- QVRAM: Controla o uso de VRAM e reduz a quantidade de memória que precisa ser ocupada simultaneamente.
- QFREEZE, QSTATE, QRebirth: Preservam o progresso da computação para que o trabalho possa continuar após uma interrupção, sem recomeçar do zero.

A Q Series pode funcionar com hardware de alto desempenho compatível e arquiteturas existentes de agendamento e redundância. O objetivo é executar mais tipos de trabalho, concluir mais tarefas, prolongar a vida útil do mesmo hardware e reduzir o custo de cada computação bem-sucedida.

A Q Series não aumenta a VRAM física nem garante suporte a todo hardware e modelo ou melhoria de desempenho em todas as situações.

### Teste real: duas GPUs trabalhando simultaneamente na mesma estação

Em 28 de novembro de 2026, utilizamos duas RTX 2080 Ti, cada uma com memória expandida para 22 GB, na mesma estação de trabalho, executando uma tarefa H3 de vídeo independente em cada GPU:

- Uma GPU usou Q Professional.
- A outra usou o modo LowVRAM original como referência.

As duas tarefas tiveram cerca de 61 minutos de execução sobreposta, e cada uma concluiu um vídeo de 468×832, 15 segundos e 360 quadros.

Condições do teste:

- Ambas as GPUs estavam trabalhando; nenhuma era uma placa de reserva.
- A VRAM das duas GPUs não foi combinada em um único pool de 44 GB.
- Não foi um teste de failover.

Isso demonstra que as duas GPUs da mesma máquina podem executar tarefas independentes em paralelo nessa configuração. Não significa que todos os modos Q tenham sido validados simultaneamente nas duas GPUs. CPU, memória do sistema e outros recursos do host continuam compartilhados, portanto os resultados devem ser testados de acordo com a carga de trabalho.

### Adoção empresarial: validar com dados

Os registros DEV13 GOLD abaixo incluem um teste nativo de 4K de cinco quadros em uma única GPU e um caso de conclusão após OOM controlado. São evidências em hardware real sob condições específicas, ainda não validadas na RTX PRO 6000 ou em diversos modelos empresariais.

Na avaliação empresarial, recomendamos manter constantes o modelo, a precisão, o comprimento do contexto ou a resolução e o número de tarefas simultâneas, comparando:

- Pico de uso de VRAM
- Taxa de conclusão integral das tarefas e número de ocorrências de OOM
- Tempo de recuperação
- Vazão e latência
- Custo total por tarefa bem-sucedida (incluindo hardware, eletricidade e software)

Também é possível testar se a capacidade de reserva dedicada pode ser reduzida sem alterar o nível de serviço (SLA). Falhas físicas reais ainda exigem que uma GPU ou um nó saudável assuma o trabalho, e não garantimos que todas as GPUs reservadas possam ser liberadas.

[NVIDIA RTX PRO 6000 Blackwell](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/) · [NVIDIA GPU time-slicing](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html) · [Hugging Face Accelerate](https://huggingface.co/docs/accelerate/concept_guides/big_model_inference)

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

## 5｜Qualidade e comparabilidade

A comparação histórica de No Q e X3 com mesma semente, 480p/15 segundos e 360 quadros apresentou PSNR em tons de cinza agregado de 14,99 dB e SSIM médio de 0,6856. São medidas de diferenças de pixels e estrutura, não porcentagem de perda de qualidade percebida. Foram usadas placas distintas e No Q com LowVRAM; não é regressão de qualidade de C5 na mesma placa. A avaliação cega independente está pendente; não se pode afirmar qualidade idêntica de Turbo e Professional.

## 6｜Recuperação e confiabilidade

O caso GOLD 4K de cinco quadros com CUDA OOM real e controlado concluiu a entrega audiovisual nativa após recuperação no mesmo trabalho. Uma comparação 4K anterior de 56 quadros registrou OOM real na rota No Q e recuperação controlada na outra rota, sem concluir o vídeo completo. No Q 1080p de 15 segundos com OOM e Professional 1080p de 2 segundos bem-sucedido na mesma placa são cargas distintas, não A/B equivalente. Alegações mais fortes de mesma tarefa aguardam registros primários. PRE-OOM é diferente de CUDA OOM; recuperação controlada não garante recuperação de falhas arbitrárias ou progresso não salvo.

## 7｜Comercialização e plataformas

A pesquisa inicial de instalação Windows concluiu 1.000 transações controladas de instalação/desinstalação, não 1.000 renderizações GPU. Os sucessos GOLD e C5 se limitam a cargas reais especificadas. Em 8 de dezembro de 2026, o instalador beta público Windows R10 está disponível para download, sem assinatura Authenticode; a ativação por convite compartilhado de 14 dias aguarda implantação. Licenças dos modelos, elegibilidade regional, máquinas limpas dos clientes e validação de todos os modos são requisitos separados. O macOS usa implementação nativa com contrato de produto Q compartilhado, não uma cópia do runtime Windows.

## 8｜Evidências e avaliação adicional

É necessário distinguir entrega efetiva de mídia, regressão limitada de módulos, execução instalada mas incompleta e objetivos futuros. Avalie primeiro a conclusão, depois tempo, qualidade, taxa de falhas e recuperabilidade. Testes externos devem conferir hardware, licenças dos modelos e condições de saída. Smoke tests, sucessos isolados e roteiros não são garantias universais. Evidências proprietárias completas permanecem com acesso controlado; revisões externas usam resultados aprovados e desidentificados.

## Fontes públicas e leitura adicional

- [RC4.3](../Q-Framework-v1.0-RC4.3-EN.md)
- [RC4.4](../Q-Framework-v1.0-RC4.4-ZH-TW-REVIEW.md)
- [RC4.5](../Q-Framework-v1.0-RC4.5-ZH-TW.md)
- [Public evidence ledger](../../docs/claim-ledger.md)
- [BlackBox disclosure policy](../../docs/blackbox-disclosure-policy.md)
- [Windows beta application](../../docs/windows-beta-application.md)

**HAVEFUN Q-Framework × Temporal Möbius — Beyond OOM. Beyond Hardware. Beyond Boundaries.**
