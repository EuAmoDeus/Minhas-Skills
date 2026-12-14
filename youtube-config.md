# 🎬 Skill `youtube-config` (`/youtube-config`)

A skill **`youtube-config`** transforma o Claude em um assistente completo de pré-publicação para o YouTube. A partir do vídeo, da transcrição e do mapa de calor de audiência do canal, ela realiza uma **auditoria de conformidade com as políticas do YouTube** e entrega todos os **metadados prontos para publicação**, incluindo **dois formatos de JSON** para preenchimento automático no YouTube Studio via extensões de navegador.

---

## 🎯 Quando a skill é ativada

A skill é acionada sempre que o usuário envia o comando `/youtube-config` ou solicita qualquer uma das tarefas abaixo (mesmo de forma parcial):
- Verificação de políticas, diretrizes ou risco de strike/desmonetização;
- Geração de título, descrição, capítulos, hashtags ou tags;
- Prompt de thumbnail para IA;
- Sugestão de melhor dia/horário para agendamento;
- Geração do JSON de configuração para upload no YouTube Studio.

---

## 📥 Insumos necessários

Para gerar a configuração completa, a skill trabalha com **3 insumos**:

| Insumo | O que é | Como é obtido |
| :--- | :--- | :--- |
| **Vídeo** | Arquivo final (`.mp4`, `.mov`, `.mkv`, `.webm`) | **Buscado automaticamente** nos anexos atuais, na pasta de uploads (`/mnt/user-data/uploads`, `bruto/`) ou no histórico recente de conversas (regra dos 2 arquivos mais recentes). |
| **Transcrição** | Texto com timestamps (`.srt`, `.vtt`, `.txt`, `.json`) | **Buscada automaticamente** nos mesmos locais (`trabalho/transcricao.json` etc.). É o insumo principal da análise. |
| **Relatório de audiência** | Print ou PDF do relatório *"Quando seus espectadores estão no YouTube"* | **Nunca é reutilizado do histórico.** Deve ser enviado atualizado na conversa atual para garantir horários precisos. |

---

## ⚙️ Como funciona (Passo a passo)

### 1. Compreensão do conteúdo
- Lê a transcrição do início ao fim para identificar tema central, promessa, palavras-chave e mudanças de assunto.
- Se disponíveis no ambiente, utiliza `ffprobe` (para conferir a duração real do vídeo) e `ffmpeg` (para extrair frames em intervalos regulares e manter coerência visual na thumbnail e na auditoria).
- Mantém fidelidade estrita ao vídeo, sem inventar fatos, números ou promessas.

### 2. Verificação de políticas do YouTube (Compliance)
Antes de gerar os metadados, a skill realiza uma auditoria preventiva para evitar **strikes, advertências, restrição de idade, desmonetização ou bloqueios**:
- **Consulta em tempo real:** Em vez de confiar apenas na memória, busca e lê as páginas oficiais atuais do YouTube (`support.google.com/youtube`, `youtube.com/howyoutubeworks`) usando `web_search` e `web_fetch`.
- **Roteiro completo (`references/checklist-politicas.md`):** Verifica 11 áreas críticas, incluindo spam/práticas enganosas, segurança infantil, conteúdo violento/perigoso, bens regulamentados, desinformação, privacidade, direitos autorais/marcas, adequação a anunciantes (monetização), conteúdo sintético/IA, conteúdo para crianças e os próprios metadados gerados.
- **Relatório transparente e classificado por gravidade:**
  - 🔴 **Alto:** Risco de remoção, advertência ou strike.
  - 🟠 **Médio:** Risco de restrição de idade, desmonetização ou reivindicação de direitos autorais.
  - 🟡 **Baixo:** Anúncios limitados ou infrações menores/dependentes de contexto.
- Aponta minutagem exata, trecho problemático, link oficial da regra e como corrigir, além de listar explicitamente o que não pôde ser verificado (como música de fundo ou licenças externas).

### 3. Geração dos metadados e agendamento
- **Título:** 1 título principal recomendado + 2 alternativas (idealmente até ~60–70 caracteres, com contagem informada e palavra-chave no início).
- **Descrição (até 5000 caracteres):** Estruturada com gancho inicial (até 150 caracteres), resumo, passo a passo (ou pontos principais), capítulos (`MM:SS`, mínimo de 3 iniciando em `00:00` e com ao menos 10s cada), ferramentas citadas no vídeo e 3 a 5 hashtags no final.
- **Programação (Schedule):** Interpreta o mapa de calor enviado (identificando automaticamente se é a versão atual em **tons de azul** — onde o mais claro é o pico — ou a versão antiga em **roxo**). Sugere 1 opção principal e 1 alternativa sempre em **data futura**, programando de **1 a 2 horas antes do pico** de audiência.
- **Thumbnail:** Entrega um prompt detalhado em inglês para geradores de imagem (16:9, alto contraste, espaço livre no canto inferior direito para a duração do vídeo e texto curto no idioma do vídeo).
- **Tags:** 10 a 15 tags (misturando termos amplos e cauda longa), sem vírgulas internas e respeitando o teto de 500 caracteres.

### 4. Geração e validação dos JSONs de automação

A skill entrega **dois blocos JSON independentes** ao final da resposta:

1. **JSON para a extensão (Studio Filler):**
   - Estrutura em inglês com 11 campos estritos (`title`, `description`, `tags`, `thumbnail`, `visibility`, `schedule`, `made_for_kids`, `altered_content`, `monetization`, `playlist`, `auto_submit`).
   - Possui travas de segurança: `thumbnail` é sempre `null`, `auto_submit` é sempre `false`, e se a auditoria encontrar qualquer ponto de atenção (mesmo 🟡), o campo `ad_suitability_none` é marcado como `false` para que o usuário responda manualmente ao questionário de monetização.
   - **Validação automática (`scripts/validar_json.py`):** O JSON é validado via script Python antes da entrega, verificando schema, limites de caracteres, duplicidade de tags, regras de `monetization`, data futura (`--agora` / `--hoje`), formatação de capítulos e limite de hashtags.

2. **JSON para o AutoFiller Pro (última entrega):**
   - Estrutura simplificada em português (`titulo`, `descricao`, `tags`, `monetizacao`, `visibilidade`).
   - Garante compatibilidade com a extensão bloqueando caracteres proibidos (`<` e `>`) tanto no JSON quanto nos textos exibidos anteriormente.

---

## 🧩 Estrutura da pasta da skill

```text
youtube-config/
├── SKILL.md                         # Instruções principais, fluxo de trabalho e regras de saída
├── references/
│   └── checklist-politicas.md       # Guia de 11 áreas de políticas do YouTube e critérios de gravidade
└── scripts/
    └── validar_json.py              # Validador CLI em Python para o JSON da extensão Studio Filler
