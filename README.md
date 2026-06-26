<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=160&section=header&text=Apex%20Automator%20MEI&fontSize=40&fontColor=ffffff&fontAlignY=40&desc=%F0%9F%A4%96%20RPA%20de%20Emiss%C3%A3o%20de%20Guias%20Fiscais%20em%20Lote&descAlignY=65&descSize=15&animation=fadeIn" />

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Stealth](https://img.shields.io/badge/Stealth_Mode-1C1C1C?style=for-the-badge&logo=ghost&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Google Drive](https://img.shields.io/badge/Google_Drive_API-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)
![Async](https://img.shields.io/badge/Asyncio-FFD43B?style=for-the-badge&logo=python&logoColor=black)

</div>

---

> 🔒 **Código-fonte privado** — projeto desenvolvido para a Guerra Contabilidade Ltda. Disponível para demonstração e walkthrough técnico em entrevistas.

---

## 🧭 Visão Geral

**Apex Automator MEI** é um sistema de automação robótica (RPA) que acessa o portal **PGMEI da Receita Federal**, emite as guias **DAS** (Documento de Arrecadação do Simples Nacional) para uma carteira inteira de MEIs e organiza os PDFs gerados — tudo de forma autônoma e auditável.

O que antes era um trabalho manual repetitivo de horas, hoje roda de madrugada sem intervenção humana. A equipe chega de manhã com todas as guias emitidas e um relatório de auditoria pronto.

---

## 📈 Resultado

| Métrica | Antes (manual) | Depois (Apex) |
|:---|:---|:---|
| Tempo de processamento mensal | ~3 horas | < 5 minutos |
| Trabalho manual | 100% manual | **100% automatizado** |
| Taxa de sucesso | Sujeito a erro humano | **100%** |
| Auditoria | Inexistente | CSV completo por CNPJ |
| **Ganho de velocidade** | — | **97%** |

---

## ✨ Funcionalidades

### 🤖 Emissão Automática em Lote
Lê uma planilha Excel com a carteira de CNPJs e processa cada MEI em sequência — identificação, navegação até a competência correta, apuração e emissão do DAS, sem clique humano.

### 🥷 Stealth Mode (Anti-Detecção)
Utiliza `playwright-stealth` para navegar de forma natural no portal governamental, evitando mecanismos anti-automação. O bot se comporta como um usuário real (timing variável, fingerprint mascarado).

### 📅 Cálculo Inteligente de Competência
O sistema calcula automaticamente a competência de referência (mês anterior) e localiza dinamicamente o checkbox correto na grade do portal via seletores extraídos do HTML real:

```python
_data_ref     = datetime.now() - relativedelta(months=1)
_PERIODO      = f"{ANO}{_data_ref.month:02d}"   # ex: "202603"
SEL_CB_MARCO  = f'input.paSelecionado[value="{_PERIODO}"]'
```

### 📸 Auditoria Visual + Logs
A cada etapa crítica, o sistema captura **screenshots** e salva o **estado HTML** da página. Se algo falhar, o operador tem evidência completa do que aconteceu — timeout, tela de impressão ausente, erro de toast, etc.

### 📊 Relatório de Auditoria (CSV)
Cada emissão é registrada em tempo real em um CSV com CNPJ, status, motivo e timestamp — rastro completo para conferência matinal.

```
CNPJ              | Status   | Motivo            | Data_Hora
00000000000100    | SUCESSO  | DAS emitido       | 2026-03-04 09:21:43
00000000000199    | ERRO     | Timeout na grade  | 2026-03-04 09:23:11
```

### ☁️ Upload Automático para Cloud
Integração com **Google Drive API** para upload e organização automática dos PDFs gerados na infraestrutura da empresa.

---

## 🏗️ Arquitetura

```
┌──────────────────────────────────────────────────────────┐
│                    PLANILHA DE ENTRADA                     │
│              data/rota_mei_2026.xlsx (carteira)            │
└───────────────────────────┬──────────────────────────────┘
                            │ Pandas lê os CNPJs
                            ▼
┌──────────────────────────────────────────────────────────┐
│                  ENGINE DE AUTOMAÇÃO (async)              │
│                                                           │
│  Para cada CNPJ:                                          │
│  ┌────────────┐  ┌────────────┐  ┌─────────────────────┐ │
│  │  Stealth   │→│  Identifica │→│  Seleciona período   │ │
│  │  Browser   │  │  no PGMEI  │  │  + Emite DAS         │ │
│  └────────────┘  └────────────┘  └──────────┬──────────┘ │
│                                              │            │
│         ┌────────────────────────────────────┘            │
│         ▼                                                  │
│  ┌─────────────┐   ┌──────────────┐   ┌───────────────┐  │
│  │  Download   │   │  Screenshot  │   │  Log CSV em   │  │
│  │  do PDF     │   │  + HTML      │   │  tempo real   │  │
│  └──────┬──────┘   └──────────────┘   └───────────────┘  │
└─────────┼─────────────────────────────────────────────────┘
          │
          ▼
┌──────────────────────┐     ┌──────────────────────────┐
│   PASTA OUTPUT/       │────▶│    Google Drive API      │
│  DAS_<CNPJ>_<MES>.pdf │     │   (upload organizado)    │
└──────────────────────┘     └──────────────────────────┘
```

---

## 🛠️ Stack Tecnológica

| Tecnologia | Uso |
|:---|:---|
| **Python 3.11+** | Linguagem principal (asyncio) |
| **Playwright (async)** | Automação de navegador |
| **playwright-stealth** | Evasão de detecção anti-bot |
| **Pandas + openpyxl** | Leitura da carteira de CNPJs (Excel) |
| **Google Drive API** | Upload automático dos PDFs gerados |
| **CSV nativo** | Relatório de auditoria em tempo real |

---

## 🧠 Decisões Técnicas

### Por que Playwright (e não Selenium)?
Playwright oferece auto-waiting nativo (espera elementos ficarem prontos sem `sleep` manual), API assíncrona real e melhor estabilidade em portais governamentais lentos. O suporte a `stealth` também é mais maduro.

### Por que async?
O processamento de dezenas de CNPJs se beneficia de controle assíncrono fino — timeouts configuráveis por etapa, recuperação de falhas sem travar o lote inteiro e logs em tempo real.

### Por que seletores extraídos do HTML real?
O portal PGMEI não usa IDs estáveis na grade de períodos. Em vez de confiar em seletores frágeis, o sistema localiza o checkbox pelo `value` da competência (formato `AAAAMM`), garantindo precisão mesmo com mudanças de layout.

### Robustez acima de tudo
O sistema trata explicitamente os modos de falha do portal: timeout na grade, tela de impressão que não aparece, toasts de erro, download que falha. Cada um gera evidência (screenshot + HTML) e registra o motivo no CSV — nada falha silenciosamente.

---

## 📁 Estrutura do Projeto

```
apex-automator-mei/
├── main.py                  # Engine de automação (async + Playwright)
├── config.py                # Configurações + função de log CSV
├── data/
│   └── rota_mei_2026.xlsx   # Carteira de CNPJs (entrada)
├── output/
│   └── DAS_<CNPJ>_<MES>.pdf # Guias emitidas
├── logs/
│   ├── debug_*.png          # Screenshots de auditoria
│   └── estado_*.txt         # Estado HTML em falhas
├── relatorio_madrugada.csv  # Auditoria de cada emissão
└── requirements.txt
```

---

## 👤 Autor

**Roosevelt Bispo** — Engenheiro de Software | IA & Automação

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/roosevelt-bispo-928497290/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/roosevelt07)

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=80&section=footer&animation=fadeIn" />
</div>
