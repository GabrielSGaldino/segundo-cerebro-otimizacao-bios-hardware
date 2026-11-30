# 🧠 Segundo Cérebro: Especialista em Otimização de BIOS, Undervolt e Arquitetura Térmica

Repositório de documentação do desafio prático de **IA Generativa & Gemini Notebook (NotebookLM)** da DIO. O projeto consiste na criação de um segundo cérebro técnico especializado em ajuste fino de BIOS avançada, calibração de tensão (*undervolt*), gestão térmica e configuração de inicialização em notebooks gamer, apoiado exclusivamente em fontes curadas em múltiplos formatos (vídeos técnicos e documentação estruturada).

---

## 🎯 Objetivo do Caderno
> *"Criar um especialista técnico em otimização de BIOS avançada, controle de tensão (undervolt) e gestão térmica compartilhada em notebooks gamer, capaz de orientar ajustes seguros de parâmetros energéticos e validar estabilidade por meio de metodologia empírica A/B."*

---

## 📚 Fontes Selecionadas e Critérios de Curadoria

Para evitar alucinações sobre configurações críticas de hardware e unir teoria de arquitetura com testes práticos de bancada, foram selecionadas 5 fontes em dois formatos distintos:

1. **Acer nitro V15 Rtx 4060 underclock i7 13620h BIOS avançada 1050milivolts (`@JTEC_INFO` / `@lucasishii`)** *(Vídeo — YouTube)*
   * **Por que entrou:** Demonstração empírica na BIOS avançada do Acer Nitro V15 (i7-13620H) navegando até `Power & Performance > CPU Power Management > CPU VR Settings > Core/IA VR Settings`, mostrando por que alterações em `AC/DC Loadline` podem ser revertidas pelo firmware e como o ajuste de `Voltage Limit` para `1050 mV` estabilizou as temperaturas abaixo de 72 °C no Cinebench R23 sem *thermal throttling* e com menor rotação das ventoinhas.
2. **Acer Nitro V15 - Configuração de BIOS e Boot por USB (Bruna Andrade)** *(Vídeo — YouTube)*
   * **Por que entrou:** Passo a passo prático de acesso às opções ocultas da BIOS (`Ctrl + S` na aba *Main*), desativação do `VMD Controller` para reconhecimento de armazenamento NVMe na instalação limpa do Windows 11, ajuste do touchpad (`I2C` para `PS2`), ativação do `F12 Boot Menu` e alerta crítico sobre a reativação automática do `VMD Controller` após atualizações de BIOS.
3. **Guia Técnico 01 — Arquitetura Intel Raptor Lake-H (PL1, PL2, Tau e Loadlines)** *(Documento Técnico)*
   * **Por que entrou:** Fundamenta teoricamente os limites de potência sustentados (`PL1`) e de rajada (`PL2`), a janela temporal `Tau`, o papel de impedância de `AC/DC Loadline`, o teto de tensão `IA VR Voltage Limit` e o escalonamento híbrido entre P-Cores e E-Cores via `Speed Shift (EPP)`.
4. **Guia Técnico 02 — Undervolt de GPU (Curva V/F), VBIOS e Orçamento Térmico Compartilhado** *(Documento Técnico)*
   * **Por que entrou:** Complementa a otimização da CPU detalhando o ajuste da curva V/F da GPU dedicada via MSI Afterburner, os riscos físicos de modificações de VBIOS acima do limite da fonte externa (135W) e VRMs, *bypass* de Optimus via saída de vídeo dedicada e o impacto da memória DDR5 Dual-Channel e SSDs PCIe 4.0 na estabilidade de *1% Low*.
5. **Checklist 03 — Metodologia Empírica de Testes, Validação e Segurança na BIOS** *(Guia Metodológico)*
   * **Por que entrou:** Estabelece o protocolo científico de testes A/B (isolamento de uma variável por vez a partir de uma *baseline*), monitoramento de telemetria (`Thermal Throttling`, `Power Limit Throttling`) e recuperação de instabilidades (`WHEA_UNCORRECTABLE_ERROR`).

---

## 🧭 Diretriz de Comportamento (System Prompt)

```text
Atue como um engenheiro especialista em arquitetura de hardware, ajuste fino de BIOS e gestão térmica de notebooks de alto desempenho. Responda de forma objetiva, técnica e estruturada em tópicos. Baseie suas recomendações estritamente nas fontes fornecidas neste caderno, citando a origem de cada parâmetro técnico. Caso uma pergunta exija dados não presentes nas fontes, informe explicitamente que não há informação suficiente no caderno antes de sugerir qualquer hipótese. Sempre inclua alertas de segurança e validação empírica ao mencionar alterações de tensão ou limites de potência.
