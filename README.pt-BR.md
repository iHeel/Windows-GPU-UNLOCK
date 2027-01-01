# Windows GPU UNLOCK

[English](README.md) | **Português (Brasil)** | [한국어](README.ko.md)

Projeto experimental da comunidade para desbloquear a GPU na UEFI e transferir o controle diretamente ao Windows.

[![Entrar no Discord](https://img.shields.io/badge/Join%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/WjKsjEqxF)
[![Conferir compatibilidade](https://img.shields.io/badge/Compatibility-455A64?style=for-the-badge)](docs/COMPATIBILITY.en.md)
[![Contribuir com o projeto](https://img.shields.io/badge/Contribute-37474F?style=for-the-badge&logo=github&logoColor=white)](docs/CONTRIBUTING.en.md)
[![Pagar um café ao iHeel no Ko-fi](https://img.shields.io/badge/Buy%20me%20a%20coffee-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/iheel)

## X99 e RTX 3080 nesta versão

Esta versão deriva de [impacifist/Windows-GPU-UNLOCK](https://github.com/impacifist/Windows-GPU-UNLOCK) e acrescenta um perfil experimental para a **RTX 3080 de 10 GB sem LHR (2206)**. Em uma máquina X99 com Xeon E5-2699 v3, o [teste por USB](research/profile/evidence/x99-3080-2206-usb.md) registrou cerca de **105 TFLOPS em FP16** com acumulação em FP32. O limite estimado de fábrica era de 59 TFLOPS. A medição se refere a operações com tensores nessa máquina e não prevê o desempenho em jogos. Desligar o computador por completo desfaz a alteração.

## Por onde começar

**Quer identificar o hardware do seu PC ou relatar compatibilidade?** Comece pela verificação no Windows. Você não precisa tentar o desbloqueio. Os guias técnicos vinculados abaixo estão em inglês.

| Objetivo | Próximo passo |
| --- | --- |
| Saber quais dados compartilhar | [Guia para iniciantes](docs/START-HERE.en.md) |
| Usar uma interface gráfica ou linha de comando | [Utilitário de gerenciamento](#utilitário-de-gerenciamento) |
| Analisar arquivos já coletados | [Verificar capturas existentes](#verificar-capturas-existentes) |
| Consultar resultados de outras pessoas | [Configurações testadas e limitações](docs/CONFIRMED-SETUPS.en.md) |
| Avaliar um possível desbloqueio | [Conferir o hardware e a forma de inicialização](docs/COMPATIBILITY.en.md) |

### Verificação rápida sem reiniciar

Baixe o projeto em **Code → Download ZIP**, extraia os arquivos e abra o PowerShell na pasta extraída. Com Python 3.10 ou posterior instalado, execute o comando abaixo.

```powershell
python -I .\tools\collect_compatibility.py
```

O comando mostra dados do hardware e do driver. Ele não desbloqueia a GPU, não altera configurações e não envia dados. **Os resultados `not-assessed` e `can_unlock: false` são normais.** Remova informações pessoais antes de colar o texto revisado em um [relatório de compatibilidade](https://github.com/impacifist/Windows-GPU-UNLOCK/issues/new?template=compatibility.yml). Não anexe firmware nem cópias brutas de memória.

> [!TIP]
> Se você nunca usou Python ou o terminal, siga o [passo a passo](docs/START-HERE.en.md). Também é possível informar os dados manualmente, sem executar testes EFI.

### Utilitário de gerenciamento

O **Windows GPU UNLOCK Management Utility** reúne as ferramentas do projeto no Windows. Abra `tools/Launch-Utility.cmd` com um clique duplo ou execute o comando no terminal. O programa solicita privilégios de administrador quando necessário e permite fazer diagnósticos em modo somente leitura.

```bat
.\tools\launch-utility.cmd
```

No PowerShell, use a primeira opção para abrir a interface gráfica em tema escuro ou a segunda para consultar o hardware pelo terminal.

```powershell
# Abrir a interface gráfica em tema escuro
.\tools\launch-utility.ps1

# Consultar o hardware pela linha de comando
.\tools\launch-utility.ps1 -Cli -Action Audit
```

| Recurso | Função |
| --- | --- |
| Inventário | Identifica placa-mãe, BIOS, CPU e dispositivos PCI das GPUs NVIDIA. |
| Verificação prévia | Examina Secure Boot, Inicialização Rápida (`HiberbootEnabled`), BitLocker e integridade do carregador de inicialização. |
| Firmware | Baixa os arquivos proprietários da NVIDIA GA102 (`assets/*.bin`) e os confere com `unlock\assets.json`. |
| Pendrive | Detecta unidades FAT32 e prepara `BOOTX64.EFI` e os arquivos necessários. |
| Análise offline | Verifica capturas EFI (`DIAGnn.TXT`, `IMGnn.BIN`, `PROM.BIN`) e compara dois relatórios JSON. |
| Medições | Consulta sensores com `nvidia-smi` e orienta a validação de desempenho com cuBLAS. |
| Recuperação | Usa `bcdedit` para recolocar o Windows Boot Manager (`{bootmgr}`) em primeiro lugar na NVRAM da UEFI. |

Consulte os parâmetros, as abas e as opções de automação no [manual do utilitário](tools/gpu_unlock_utility/README.md).

## Comunidade

Participe do [Discord](https://discord.gg/WjKsjEqxF) para conversar e compartilhar pesquisas em andamento. Registre resultados reproduzíveis, revisões de código e decisões nas [issues do projeto original](https://github.com/impacifist/Windows-GPU-UNLOCK/issues) e nos pull requests para facilitar a consulta. Leia as [regras da comunidade](docs/DISCORD-RULES.en.md).

## Compatibilidade com GPUs

**Um teste bem-sucedido vale para a combinação de placa, BIOS e sistema registrada.** Confira os requisitos antes de compilar. No modo *headless*, a etapa de desbloqueio ocorre sem imagem na tela.

| GPU | Situação | Detalhes |
|---|---|---|
| **RTX 3060 12GB (GA104 / GA106)** | Teste físico por USB sem vídeo | [GA104](docs/COMPATIBILITY.en.md#profile-4-asus-prime-b660-plus-d4--rtx-3060-12gb-headless-usb) · [GA106](docs/COMPATIBILITY.en.md#profile-5-gigabyte-h610m-h--rtx-3060-12gb-ga106-headless-usb) |
| **RTX 3060 Ti 8GB (24c9 / GA104)** | Perfil LOCAL automático experimental, testado por USB por um colaborador | [Condições](docs/COMPATIBILITY.en.md#reported-local-profile-success) |
| **RTX 3070 8GB (2484 / GA104)** | Perfil LOCAL automático experimental, testado por USB por um colaborador | [Condições](docs/COMPATIBILITY.en.md#reported-local-profile-success) |
| **RTX 3070 Ti 8GB** | Teste físico em modo interno sem vídeo | [Configuração testada](docs/COMPATIBILITY.en.md#profile-2-asus-tuf-b660m-e-d4--rtx-3070-ti-aggregate-console) |
| **RTX 3080 12GB (220a / GA102)** | Perfil LOCAL experimental por USB com limitação relatada na recuperação de vídeo DisplayPort | [Configuração e testes](evidence/b550-3080-12gb-local/README.md) |
| **RTX 3080 10GB non-LHR (2206 / GA102)** | Teste experimental por USB em uma máquina X99 | [Relatório](research/profile/evidence/x99-3080-2206-usb.md) |
| **RTX 3080 10GB LHR (2216 / GA102)** | Cinco testes acompanhados em modo interno sem vídeo na Maxsun B760M D4 | [Perfil 7](docs/COMPATIBILITY.en.md#profile-7-maxsun-ms-terminator-b760m-d4--rtx-3080-lhr-aggregate-console) |
| **Outras RTX 3080 / RTX 3080 Ti** | Relatos privados ou de pesquisa, sem suporte geral no projeto original | [Configurações](docs/CONFIRMED-SETUPS.en.md) |
| **RTX 3090 FE 24GB** | Teste interno sem vídeo e experimento com várias telas e vídeo AMD na B650M | [Configuração testada](docs/COMPATIBILITY.en.md#profile-1-asus-tuf-b650m--rtx-3090-fe-original) |
| **RTX 3090 Ti 24GB** | Teste físico com método específico para cada sistema | [X870 USB](docs/COMPATIBILITY.en.md#profile-3-gigabyte-x870-aorus-elite-wifi7--rtx-3090-ti-headless-usb) · [B660M interna](docs/COMPATIBILITY.en.md#profile-6-asus-tuf-b660m-e-d4--colorful-rtx-3090-ti-internal) |

O [guia de compatibilidade](docs/COMPATIBILITY.en.md) distingue os testes dos mantenedores dos relatos de colaboradores. As verificações de compilação e os testes locais posteriores na `main` não substituem um novo teste físico de inicialização e recuperação.

A prévia **v0.3.1** contém apenas código-fonte. Esta árvore inclui alterações posteriores, como a inicialização por USB e o perfil X870. Elas não fazem parte dessa versão publicada. Compile localmente com os GUIDs das suas partições. O projeto não inclui firmware nem binários EFI privados específicos de cada partição.

[Configurações com resultados positivos](docs/CONFIRMED-SETUPS.en.md) · [Análise das issues](docs/ISSUE-AUDIT.en.md)

## Como escolher a forma de inicialização

| Método | Vídeo e interação | Guia |
| --- | --- | --- |
| Interno sem vídeo | B650M com 3090 FE ou B660M com 3070 Ti ou 3090 Ti. Monitores ligados à RTX, com interrupção temporária do vídeo. Não pressione T, U ou Enter. | [Interno](docs/HEADLESS.en.md) |
| USB sem vídeo | Configurações documentadas com RTX 3060 ou 3090 Ti. O carregador e o programa auxiliar específicos do perfil ficam em um pendrive FAT32. | [USB](docs/HEADLESS-USB.en.md) |
| Interno com vídeo AMD, manual ou automático | Perfil B650M original com vídeo da placa-mãe preservado. A opção manual exige a tecla U. | [Interno com vídeo](docs/INTERNAL-BOOT.en.md) |
| USB manual antigo | Perfil original com vídeo na GPU integrada AMD. Pressione U uma vez e use Boot Override para iniciar o Windows sem reiniciar. | [USB antigo](docs/GUIDE.en.md) |

Na B650M original com um monitor na placa-mãe e dois na RTX, consulte o [experimento com vídeo AMD](research/amd-retained/README.md). Uma inicialização manual funcionou na compilação privada registrada. A inicialização automática e a revisão integrada ainda precisam de testes físicos.

X870, B660-PLUS e H610M usam o guia USB e não estão integradas a `Configure.ps1` ou `Headless.ps1`. Os dois primeiros perfis também permitem gerar pacotes USB, mas os testes internos não validam essa opção. A versão EFI antiga para USB exige vídeo AMD. Só definir a prioridade `USB → Windows` na BIOS não transfere o controle diretamente ao Windows.

## Início rápido para o modo interno sem vídeo

<details>
<summary><strong>Avançado · Configuração interna para um perfil específico</strong></summary>

**Este exemplo se aplica à B650M com RTX 3090 FE.** Para a B660M com 3070 Ti, selecione `-HardwareProfile b660m-3070ti` na configuração e na compilação, conforme o [guia de compatibilidade](docs/COMPATIBILITY.en.md). A X870 usa o método USB separado.

Leia o [guia completo e o procedimento de recuperação](docs/HEADLESS.en.md) antes de mudar a inicialização. O exemplo exige hardware compatível, Secure Boot desativado, unidade C: do Windows totalmente descriptografada, proteção do BitLocker desativada e teclado conectado. As ferramentas não desativam a criptografia.

**Preserve a partição de sistema EFI (ESP) do Windows e a partição de recuperação.** É necessária outra ESP de pelo menos 1 GiB, em disco GPT, formatada em FAT32 e com uma letra como U:. Uma partição comum de dados FAT32 não serve. As ferramentas não criam, reduzem, excluem nem formatam partições.

São necessários Python 3.9 ou posterior, clang/lld-link **20.1.8**, as versões de dependências especificadas pelo projeto e cinco [arquivos de firmware](docs/ASSETS.en.md) obtidos localmente. Os testes de integração também exigem MSVC, Windows SDK e dados privados de teste.

Na raiz do repositório, abra o PowerShell como administrador.

```powershell
# Substitua o GUID e os caminhos pelos valores da sua máquina.
.\internal-boot\Configure.ps1 -UnlockDriveLetter U `
-WindowsEspGuid 'YOUR-WINDOWS-ESP-GUID'
.\research\headless\build-unlock.ps1 `
-Clang 'C:\TOOLS\LLVM20\bin\clang.exe' `
-LldLink 'C:\TOOLS\LLVM20\bin\lld-link.exe'

# Registrar um teste separado pelo F8 sem alterar a prioridade atual.
.\internal-boot\Headless.ps1 -Assets '.\assets' -Register
```

Sem uma opção de ação, `Headless.ps1 -Assets '.\assets'` apenas prepara os arquivos. Configurar e compilar não registra uma entrada de inicialização.

1. Salve seu trabalho e desligue o computador por completo. No firmware ASUS testado, escolha **F8 → GPU Headless UNLOCK - EXPERIMENTAL**.
2. **Aguarde sem pressionar T, U ou Enter.** Nos cinco segundos iniciais, Esc pula a liberação e o desbloqueio e inicia o Windows diretamente.
3. A tela fica preta enquanto o sistema remove o GOP da RTX. O programa auxiliar faz uma tentativa e o carregador inicia o Windows. Não reinicie nesse intervalo. Confirme que o vídeo voltou e [meça o desempenho](docs/BENCHMARK.en.md).
4. Só ative a inicialização automática se o teste pelo F8 funcionar.

```powershell
.\internal-boot\Headless.ps1 -EnableAutomatic -ConfirmedSuccess
```

A última ação coloca o modo sem vídeo em primeiro lugar, o Windows Boot Manager em segundo e desativa a Inicialização Rápida do Windows. Registrar o teste sozinho não faz essas alterações. A publicação da versão não muda a inicialização padrão do computador de pesquisa.

> [!WARNING]
> **A tecla Esc tem dois efeitos diferentes.** No início, ela leva ao Windows sem liberar a GPU. Mais tarde, durante os três segundos após a liberação, ela interrompe a execução sem restaurar o vídeo nem iniciar o Windows. Em caso de falha ou se o Windows não voltar, desligue completamente e escolha **F8 → Windows Boot Manager**.

```powershell
.\internal-boot\Headless.ps1 -RestoreWindowsFirst
```

A recuperação da prioridade do Windows funciona mesmo sem o estado salvo ou os arquivos experimentais de EFI e compilação. Para restaurar a configuração anterior da Inicialização Rápida, preserve o estado salvo e os backups. [Detalhes da recuperação](docs/HEADLESS.en.md#recovery)

</details>

## Resultados e limites da B650M original

Na execução bem-sucedida da B650M, o programa auxiliar registrou SS0 `0x88888888`, SS1 `0x8`, BME desativado, nenhum mapeamento restante, limpeza concluída e um FLR. O carregador verificou a topologia após a liberação antes de iniciar o Windows. O operador confirmou a volta do vídeo.

| CUDA 12.6 e cuBLAS 12.6, matriz 4096 × 4096 | Mediana de três execuções |
| --- | ---: |
| FP32 em modo estrito | 22,85 TFLOPS |
| FP16 Tensor com acumulação FP32 | 124,97 TFLOPS |
| BF16 Tensor com acumulação FP32 | 128,93 TFLOPS |

A [ferramenta de medição](docs/BENCHMARK.en.md) passou a medir TF32 separadamente depois desse teste. Por isso, a tabela não inclui TF32.

**Não houve medição de controle com a GPU bloqueada nas mesmas condições.** Esses números não permitem calcular o ganho percentual na B650M. Também não demonstram ganhos em jogos ou no ComfyUI, estabilidade prolongada, retomada da suspensão ou hibernação, nem confiabilidade em várias inicializações automáticas a frio. As [medições sem dados pessoais](evidence/headless-handoff/summary.json) e os [resultados anteriores](docs/RESULTS.en.md) descrevem experimentos distintos.

Consulte também o [perfil 2 da B660M](docs/COMPATIBILITY.en.md), os [testes USB na X870](evidence/x870-3090ti-usb/README.md) e os [testes USB da 3060 na B660-PLUS](evidence/b660plus-3060-usb/README.md). Nessa última máquina, a comparação com a GPU bloqueada em duas inicializações registrou 1,88–1,92× em FP16, 1,92–1,95× em BF16 e 1,93–1,94× em TF32. Cada resultado vale para a compilação testada. Compilações posteriores e testes de software não ampliam esse registro físico.

## Verificar capturas existentes

O [verificador offline](docs/CHECK-COMPATIBILITY.en.md) identifica se as capturas permitem gerar um perfil local automático e indica o que falta. Ele requer apenas Python 3.10 ou posterior. Não coleta novos dados nem executa o desbloqueio.

```powershell
python -I research/profile/check-compatibility.py "D:\RTX3090-UNLOCK"
```

Um resultado positivo ainda exige gerar o perfil, executar os testes locais e validar o hardware. Um resultado fora do escopo não exclui a possibilidade de já existir um perfil fixo para aquela configuração.

A opção `--json` gera um relatório com dados limitados do modelo e da topologia. Depois de revisá-lo, cole o conteúdo no campo opcional de análise offline da [issue de compatibilidade](https://github.com/impacifist/Windows-GPU-UNLOCK/issues/new?template=compatibility.yml). O guia também explica como comparar dois relatórios.

## Implementação e limites

[Inventário dos pontos de entrada e proposta de organização](docs/ENTRYPOINT-PLAN.en.md)

A [camada de famílias de GPU](docs/GPU-FAMILIES.en.md) compartilha características revisadas das famílias GA102, GA104 e GA106 e modelos idênticos de firmware. Os parâmetros específicos de cada placa e plataforma permanecem separados.

O modo sem vídeo tem um perfil próprio de compilação. Ele verifica GPU, PROM, estado PCI, código do driver de firmware, controle do dispositivo, estado inicial a frio, seletores imutáveis e limpeza. O programa auxiliar grava os registros somente em arquivos e rejeita o reaparecimento do GOP físico ou mudanças nas interfaces de console e entrada. As compilações comuns mantêm as verificações de vídeo AMD. **Não remova verificações nem substitua o hash da PROM para forçar a aceitação de outra máquina.**

| Pasta | Conteúdo |
| --- | --- |
| `tools/` | Inicializadores, interface gráfica, linha de comando, download de firmware e verificadores de compatibilidade |
| `internal-boot/`, `research/headless/` | Código de inicialização interna e sem vídeo, compilação local, instalação e testes |
| `unlock/`, `release/` | Implementação manual antiga por USB e arquivos históricos |
| `benchmark/`, `evidence/` | Ferramentas de medição e registros públicos selecionados |
| `docs/` | Compatibilidade, arquivos necessários, guias de inicialização e limitações |

O procedimento não grava a VBIOS nem substitui o driver do Windows. O teste documentado manteve o driver 617.14. Testes simulados não comprovam suporte físico. Novos sistemas exigem um [relatório de compatibilidade](docs/CONTRIBUTING.en.md) e [validação de portabilidade](docs/PORTABILITY.en.md).

O [fluxo para novas máquinas](docs/NEW-MACHINE.en.md) permite criar e testar um perfil local dentro das configurações validadas. O inventário identifica dispositivos de vídeo NVIDIA, mas a captura detalhada do fluxo genérico se limita a uma única RTX 3090, 3090 Ti, 3060 de 12 GB, 3060 Ti `24c9` ou 3070 `2484` no estado PCI/BAR revisado. Quando possível, a ferramenta registra o dispositivo PCI superior para investigar diferenças entre placas-mãe. Isso não ativa o desbloqueio nem corrige o estado PCI.

Gerar um perfil local não comprova a compatibilidade de outra máquina. As compilações para gravação em USB exigem as 22 verificações locais, incluindo nova conferência da identidade PCI, política de entrada e simulação completa da liberação do driver para aquela topologia. Perfil, dados de teste e entradas da compilação devem permanecer inalterados. A validação física continua necessária.

- **Barramento e hierarquia PCI.** A ferramenta detecta o barramento e o perfil o fixa por máquina. `-TargetBus` restringe a busca e a retomada das capturas. O modo LOCAL aceita raízes PNP0A03/PNP0A08 e até 16 nós PCI, registra toda a hierarquia e verifica o dispositivo superior imediato. O suporte a cadeias de pontes é experimental.
- **Segmentos PCI.** O modo LOCAL pode identificar um único alvo em qualquer segmento de 16 bits. Preparação, liberação e acesso PCI precisam usar o segmento e o barramento capturados. Segmentos diferentes de zero ainda precisam de testes físicos.
- **Vídeo.** No modo sem agregação, uma única RTX pode operar sem GPU integrada ou driver EDID separado. Sem esse driver, a geração e a simulação LOCAL aceitam de uma a quatro saídas NVIDIA distintas. Três e quatro saídas são experimentais. Quatro foram testadas apenas em software. Com driver EDID ou agregação, o limite é de duas.
- **Consoles AMI.** Consoles agregados reconhecidos com uma ou duas saídas podem gerar um perfil experimental. É preciso simular a preparação e a liberação para cada caso. O gerador não cria perfis com várias GPUs NVIDIA. A preparação do pacote de desbloqueio exige `-StageUnlock`.

## Licença e créditos

A adaptação e o núcleo reutilizado seguem a licença **GPL-2.0-only**. O EDK2 e os componentes com atribuição própria mantêm suas respectivas licenças. O projeto se baseia em [rough2515-hub/rtx3080-unlock-public](https://github.com/rough2515-hub/rtx3080-unlock-public/tree/a08254d269af30ace9e57237abd3d8e6c261e8f5) e [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock/tree/0ebdb1c6308b6a2072be5bf04513472942541956).

Preserve a [licença](LICENSE), os [avisos de terceiros](THIRD_PARTY_NOTICES.md) e o [histórico de alterações](CHANGES.md). Esta distribuição do código-fonte não inclui firmware NVIDIA, imagens de PROM ou BIOS, drivers nem DLLs do CUDA.
