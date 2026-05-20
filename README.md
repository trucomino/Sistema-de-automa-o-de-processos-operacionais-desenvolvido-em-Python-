<img width="1421" height="895" alt="image" src="https://github.com/user-attachments/assets/b6639d9e-0cd2-420b-9f50-26636264540c" /># Sistema-de-automa-o-de-processos-operacionais-desenvolvido-em-Python-

Transforma 1h30 de trabalho manual em 20 minutos de pipeline automatizado.


## O problema que este sistema resolve

Analistas de segurança e operações repetiam semanalmente o mesmo ciclo manual: abrir planilhas brutas, copiar dados para templates, limpar formatos, atualizar tabelas dinâmicas, escrever laudos técnicos e salvar em múltiplos destinos. Cada etapa carregava risco de erros humanos. Cada variação de formato quebrava o processo.

**O impacto:**
- +1h30 por cliente, por execução
- Retrabalho recorrente por inconsistências de formato
- Laudos sem padronização entre analistas
- Zero rastreabilidade de onde o processo falhou

Este sistema foi construído para eliminar esse ciclo inteiramente massivo.

---

## Demonstração

<div align="center">
  <img src="docs/screenshot.png" alt="Interface do sistema" width="900" />
</div>

> Dashboard de controle com checklist em tempo real, logs de execução, ROI calculado por execução e assistente de IA local para diagnóstico de erros.

---

## O Impacto operacional

| Métrica | Antes | Depois |
|---|---|---|
| ⏱️ Tempo por execução | ~1h30 | ~20min |
| 📉 Redução operacional | — | **77,8%** |
| 🚀 Ganho de produtividade | — | **4,5×** |
| 📅 Economia mensal (22 dias) | — | **+25h recuperadas** |
| ❌ Erros de formato no output | Recorrentes | **~zero** |
| 📋 Rastreabilidade | Nenhuma | **100% — log por etapa** |


## Arquitetura do pipeline

```
Arraste as planilhas aqui/
  └── Cliente/
              │
              ▼
         [ Flask Interface ]
              │
    ┌─────────┴─────────┐
        │  processar.py  │
    │  - Detecta arquivos      │
    │  - Seleciona template    │
    │  - Preenche Source >>    │
    │  - Atualiza PivotTables  │
    │  - Aplica hardening      │
    └──────────┬──────────┘
               │
    ┌──────────┴──────────┐
    │   laudo_coleta.py   │  ← extrai KPIs e métricas
    │   laudo_texto.py    │  ← gera texto do laudo
    │   administrators.py │  ← processa pivot de admins
    └──────────┬──────────┘
               │
    ┌──────────┴──────────┐
    │  gerar_pdf_html.py  │  ← Playwright → PDF executivo
    └──────────┬──────────┘
               │
    ┌──────────┴──────────┐
    │ onedrive_upload.py  │  ← espelha em OneDrive
    └─────────────────────┘
              │
           Finalizado/
             └── Planilhas Geradas/
                   
```

---

## Features

### ⚡ Pipeline orquestrado
- Detecção automática de arquivos na pasta de entrada
- Processamento sequencial com gestão de fila
- Suporte a múltiplos clientes simultâneos
- Checkpoint de progresso — retoma após falhas

### 📊 Tratamento inteligente de Excel
- Limpeza e normalização de dados com Pandas
- Preenchimento de templates formatados via OpenPyXL
- Atualização de PivotTables via COM (pywin32)
- Remoção de linhas duplicadas e formatação residual
- AutoFit, bordas e estilos aplicados programaticamente

### 🖥️ Logs em tempo real
- Streaming de logs via Server-Sent Events (SSE)
- Cada etapa registrada com timestamp e status
- Histórico persistido por execução
- Filtros por nível (OK / INFO / WARN / ERROR)

### 📑 Relatório executivo PDF
- Template HTML dinâmico com KPIs calculados
- Comparativo com mês anterior automático
- Identificação de hosts críticos, sem baseline e EOL
- Renderização via Playwright com fidelidade pixel-perfect

### 🤖 IA local para diagnóstico
- Assistente embutido sem internet nem API externa
- Analisa os logs da execução atual
- Identifica padrões de erro e sugere correções
- Respostas contextualizadas ao ambiente do cliente

### ☁️ Sincronização OneDrive
- Espelhamento automático pós-execução
- Preserva estrutura de pastas por cliente
- Resolução inteligente do caminho de destino
- Suporte a múltiplos formatos (xlsx, xlsm, pdf)

---

## Instalação

### Pré-requisitos

- Python 3.11 ou superior
- Microsoft Excel instalado (necessário para COM/pywin32)
- Windows 10/11

### requirements.txt

```
flask>=2.3
pandas>=2.0
openpyxl>=3.1
pywin32>=306
playwright>=1.40
apscheduler>=3.10
```

### Execução

```bash
# Inicie a interface web
python app.py

# Acesse no navegador

## Estrutura do projeto

```
Engine/
├── app.py                    # Flask — interface web e orquestrador
├── config.py                 # Configurações centralizadas
├── gerar_pdf_html.py         # Geração de PDF com Playwright
├── Report.html               # Template do relatório executivo
├── Core/
│   ├── processar_principal.py    # Pipeline principal de processamento
│   ├── laudo_coleta.py           # Coleta de KPIs e métricas
│   ├── laudo_texto.py            # Geração de texto do laudo técnico
│   ├── administrators.py         # Processamento de planilha
│   ├── onedrive_upload.py        # Sincronização com OneDrive
│   └── e-mail.py  # Envio automático por e-mail (WIP)
└── templates/
    └── index.html                # Interface web
```

## Configuração avançada

### Agendamento automático

```python
# Em config.py ou via interface web
# Executa todo dia 15 às 08:00
agenda = {"hora": 8, "minuto": 0, "dia": 15}
```

### Variáveis de ambiente

| Variável | Descrição | Padrão |
|---|---|---|
| `PROJETO_BASE_DIR` | Diretório raiz do projeto | Detectado automaticamente |
| `ONEDRIVE_AUTOMACAO_DIR` | Destino no OneDrive | Detectado automaticamente |

---

## Roadmap

- [x] Pipeline de processamento Excel
- [x] Interface web com logs em tempo real
- [x] Geração de PDF executivo
- [x] Sincronização OneDrive
- [x] IA local para diagnóstico
- [x] Agendamento automático
- [ ] Envio automático por e-mail
- [ ] Dashboard de histórico de execuções
- [ ] Suporte a múltiplos templates configuráveis
- [ ] API REST documentada
- [ ] Deploy em container Docker

---

## Sobre o autor

**Gabriel Torres Georgeto — Profissional em transição para TI com foco em Segurança da Informação e automação de processos.

Background em Direito que hoje se traduz em capacidade analítica, atenção a detalhe e visão sistêmica para resolver problemas complexos com código.

Certificações: **CompTIA Security+ SY0-701** · **LPI Linux Essentials** · **Qualys VMDR & CSAM**

Atualmente estagiário de Blue Team.

---

## Contato

- 💼 [LinkedIn](https://linkedin.com/in/gabriel-torres-georgeto)
