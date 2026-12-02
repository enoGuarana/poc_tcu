# 🔍 Sistema de Auditoria Automática de Código - TCU

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-red.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Status](https://img.shields.io/badge/Status-Protótipo-yellow.svg)

## 📌 O que é este projeto?

Um **robô auditor de código** que analisa automaticamente programas Python seguindo as normas do Tribunal de Contas da União (TCU). 

**Problema que resolve:** Antes, auditores humanos precisavam ler centenas de linhas de código manualmente. Agora, um sistema automatizado faz isso em segundos!

**Público-alvo:** 
- 🏛️ Órgãos públicos que precisam de código auditado
- 👨‍💻 Desenvolvedores que querem validar código antes de enviar
- 📊 Auditores do TCU que precisam otimizar seu trabalho

---

## 🎯 Funcionalidades Principais

### ✅ Análise Automática
- Verifica tratamento de erros (`try/except`)
- Detecta presença de sistema de logs
- Avalia documentação do código
- Identifica vulnerabilidades de segurança

### 📊 Dashboard Interativo
- Gráficos de evolução da qualidade
- Métricas em tempo real
- Histórico completo de auditorias
- Exportação de relatórios

### 🔒 Segurança
- Integração com Bandit (análise de segurança)
- Verificação de dependências vulneráveis
- Detecção de padrões perigosos (`eval`, `exec`)

---

## 🚀 Como instalar e executar

Requer Python 3.8 ou superior.

```bash
git clone https://github.com/enoGuarana/poc_tcu
cd poc_tcu
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scriptsctivate
pip install -r requirements.txt
```

Há duas interfaces:

```bash
streamlit run app.py                  # versão simples, com modo simulação
streamlit run dashboard_auditoria.py  # dashboard completo, com histórico e exportação
```

- **Modo simulação** (`app.py`): funciona sem as ferramentas externas e usa verificações básicas no texto do código.
- **Modo real**: chama as ferramentas instaladas na máquina. As que não estiverem instaladas são ignoradas, e o resultado informa isso.

## 🧰 Ferramentas integradas

| Ferramenta | O que verifica |
|---|---|
| [Bandit](https://bandit.readthedocs.io/) | Padrões inseguros em código Python |
| [Pylint](https://pylint.readthedocs.io/) | Qualidade e estilo |
| [Safety](https://pypi.org/project/safety/) | Vulnerabilidades conhecidas em dependências |
| [Semgrep](https://semgrep.dev/) | Regras de análise estática (opcional; instale à parte) |

## 📁 Estrutura

| Arquivo | Função |
|---|---|
| `ferramentas_auditoria.py` | Executa as ferramentas e consolida o resultado da auditoria |
| `dashboard_auditoria.py` | Dashboard Streamlit: métricas, evolução, alertas, histórico e exportação em JSON |
| `app.py` | Interface simplificada com modo simulação |

## ⚠️ Escopo

Esta é uma prova de conceito. Ela automatiza verificações técnicas e não substitui a análise de um auditor. O histórico exibido em `app.py` usa dados de exemplo.

## 📄 Licença

MIT
