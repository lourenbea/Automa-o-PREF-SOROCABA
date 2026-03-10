# MVP — App de Emissão de Boleto/Guia TFE (Prefeitura de Barueri)

## 1) Objetivo
Criar um app de automação para processar emissão de guias TFE em lote no portal da Prefeitura de Barueri, com entrada via planilha, download de PDF, padronização de nome de arquivo e planilha final de resultados por linha.

---

## 2) Escopo funcional do MVP

### Entradas
- Planilha de entrada (`.xlsx` ou `.csv`) com colunas:
  - `CNPJ`
  - `IM`
  - `VENCIMENTO` (formato preferencial `dd-mm-aaaa`)
  - `IMPOSTO` (ex.: `TFE`)

### Processamento
1. Abrir portal:  
   `https://portal.barueri.sp.gov.br/empresa/minha-empresa/2-via-carne-iss-taxas`
2. Buscar primeiro por `CNPJ` (quando informado).
3. Se não houver `CNPJ` válido/preenchido, buscar por `IM`.
4. Executar as 3 validações anti-robô existentes na tela.
5. Avançar para listagem de débitos/guias.
6. Clicar em **Emitir boleto**.
7. Na segunda tela, identificar o item correto por:
   - tipo de imposto (`IMPOSTO`),
   - vencimento (`VENCIMENTO`),
   - e validações adicionais (valor, descrição, competência, se disponível).
8. Baixar o PDF.
9. Renomear e salvar no padrão:  
   `TFE - CNPJ - VENCIMENTO - VALOR.pdf`

### Saídas
- PDFs baixados na pasta de saída.
- Planilha final com status por linha.
- Logs detalhados por linha.
- Lista de reprocessamento apenas para erros.

---

## 3) Arquitetura do app

## 3.1 Camadas
1. **Interface de execução (CLI + opcional UI web simples)**
   - Recebe parâmetros (arquivo de entrada, pasta de saída, modo reprocesso, headless/headful).
2. **Orquestrador de lote**
   - Percorre as linhas da planilha, controla retries, timeout e estado.
3. **Módulo de automação web (Playwright)**
   - Encapsula passos de navegação no portal e extração/download.
4. **Módulo de parser/normalização de dados**
   - Valida CNPJ, IM, datas, nomes de arquivo, moeda.
5. **Módulo de persistência de resultados**
   - Gera planilha final e logs estruturados (`.csv`/`.jsonl`).
6. **Módulo de observabilidade**
   - Logging por linha, métricas básicas (sucesso, sem débito, robô, erro).

## 3.2 Estrutura de pastas sugerida
```text
barueri-tfe-bot/
  src/
    app/
      main.py
      config.py
      runner.py
    domain/
      models.py
      status.py
      validators.py
    infra/
      spreadsheet_reader.py
      spreadsheet_writer.py
      logger.py
      file_namer.py
    automation/
      browser_factory.py
      portal_page.py
      captcha_solver.py
      issue_flow.py
    services/
      issue_service.py
      retry_service.py
  tests/
    unit/
    integration/
  input/
  output/
    pdf/
    logs/
    reports/
  requirements.txt
  README.md
```

---

## 4) Fluxo de telas

## 4.1 Tela 1 — Consulta e validação
- Preencher campo de busca (`CNPJ` prioritário; fallback `IM`).
- Acionar pesquisa.
- Resolver as 3 validações anti-robô (na ordem exigida pela página).
- Tratar mensagens:
  - cadastro não encontrado,
  - sem débitos,
  - bloqueio de validação,
  - timeout.

## 4.2 Tela 2 — Emissão
- Listar itens disponíveis para emissão.
- Filtrar item correspondente ao `IMPOSTO` + `VENCIMENTO`.
- Clicar em **Emitir boleto** do item correto.
- Confirmar geração e capturar arquivo PDF.

---

## 5) Lógica de automação (passo a passo técnico)

1. Inicializar navegador/contexto Playwright com diretório de download dedicado.
2. Para cada linha da planilha:
   - gerar `correlation_id` (ex.: `linha_00023`).
   - validar entrada (CNPJ/IM obrigatoriedade condicional, data, imposto).
   - abrir página inicial do portal.
   - preencher busca (CNPJ primeiro).
   - executar validações anti-robô.
   - aguardar transição para resultado.
   - detectar cenário:
     - **não encontrado**,
     - **sem débito**,
     - **erro robô**,
     - **com itens para emissão**.
   - caso haja itens:
     - localizar item-alvo;
     - disparar emissão;
     - interceptar download;
     - extrair valor e vencimento final exibidos na guia;
     - salvar no padrão.
   - registrar status final da linha.
3. Exportar planilha de saída e arquivo de reprocesso.

### Estratégias para robustez
- Esperas explícitas (locator-based), evitando sleeps fixos.
- Retry curto para falhas transitórias (navegação e carregamento).
- Circuit breaker por linha (não travar lote inteiro).
- Screenshot em falhas de automação.
- Captura de HTML da tela de erro para diagnóstico.

---

## 6) Estrutura de planilha

## 6.1 Planilha de entrada
| Coluna      | Obrigatória | Regra |
|-------------|-------------|-------|
| CNPJ        | Condicional | Prioritária. Se vazio, IM deve estar preenchida. |
| IM          | Condicional | Usada como fallback quando CNPJ ausente/inválido. |
| VENCIMENTO  | Sim         | `dd-mm-aaaa` (normalizar internamente). |
| IMPOSTO     | Sim         | Para MVP, aceitar `TFE` e validar lista permitida. |

## 6.2 Planilha de saída
| Coluna                | Descrição |
|-----------------------|-----------|
| LINHA_ORIGEM          | Índice da linha de entrada |
| CNPJ                  | CNPJ processado |
| IM                    | IM processada |
| VENCIMENTO_SOLICITADO | Valor de entrada |
| IMPOSTO               | Imposto de entrada |
| STATUS                | `SUCESSO`, `NAO_ENCONTRADO`, `SEM_DEBITO`, `ERRO_ROBO`, `ERRO_SISTEMA` |
| MOTIVO                | Mensagem detalhada |
| VALOR_GUIA            | Valor final da guia (quando houver) |
| VENCIMENTO_GUIA       | Vencimento final encontrado |
| ARQUIVO_SALVO         | Nome do PDF salvo |
| TENTATIVAS            | Quantidade de tentativas |
| TIMESTAMP             | Data/hora final da execução da linha |

## 6.3 Arquivo de reprocessamento
Gerar `reprocessar.csv` contendo apenas linhas com status:
- `ERRO_ROBO`
- `ERRO_SISTEMA`

Opcionalmente incluir `NAO_ENCONTRADO` se houver estratégia de nova checagem.

---

## 7) Tratamento de erros

## 7.1 Taxonomia de erros
- **Erro de dados**: entrada inválida (CNPJ e IM vazios, data inválida, imposto inválido).
- **Erro de robô**: validações anti-bot não concluídas/recusadas.
- **Erro de negócio**: sem débitos ou contribuinte não encontrado.
- **Erro técnico transitório**: timeout, queda temporária do portal.
- **Erro técnico persistente**: mudança de layout/selectors, falha não recuperável.

## 7.2 Política de retry
- `Erro técnico transitório`: até 2 retries por linha.
- `Erro de robô`: 1 retry imediato + registrar para reprocessamento manual/semiassistido.
- `Erro de dados`: sem retry.
- `Sem débito` / `Não encontrado`: sem retry no mesmo ciclo.

## 7.3 Evidências de falha
Salvar por linha em caso de erro:
- screenshot (`.png`)
- HTML da página (`.html`)
- stack trace resumido no log

---

## 8) Sugestão de stack

## 8.1 Stack recomendada
- **Linguagem**: Python 3.11+
- **Automação web**: Playwright
- **Leitura/escrita de planilhas**: `pandas` + `openpyxl`
- **Validação de dados**: `pydantic`
- **CLI**: `typer`
- **Logs**: `structlog` ou `logging` com JSON
- **Empacotamento**: `poetry` ou `pip-tools`
- **Containerização**: Docker (opcional, recomendado para execução padronizada)

## 8.2 Por que essa stack
- Playwright é robusto para portais com navegação dinâmica.
- Python reduz tempo de implementação para MVP.
- Pandas/openpyxl simplificam integração com equipes operacionais que usam Excel.

---

## 9) MVP pronto para desenvolvimento (backlog objetivo)

## 9.1 Sprint 1 — Fundacional (2 a 3 dias)
- Inicializar projeto e configurações.
- Criar modelo de entrada/saída.
- Implementar leitura da planilha e validação de dados.
- Implementar logger estruturado.

## 9.2 Sprint 2 — Fluxo principal do portal (3 a 5 dias)
- Implementar navegação da Tela 1 (consulta).
- Implementar tratamento das 3 validações anti-robô.
- Implementar detecção de cenários (`sem débito`, `não encontrado`, etc.).

## 9.3 Sprint 3 — Emissão e download (2 a 4 dias)
- Implementar Tela 2 e seleção do item correto.
- Download do PDF e padronização de nome.
- Persistência da planilha final.

## 9.4 Sprint 4 — Robustez operacional (2 a 3 dias)
- Retry por categoria de erro.
- Captura de evidências (screenshot/html).
- Geração de `reprocessar.csv`.
- Testes de integração com massa de dados realista.

---

## 10) Regras de negócio consolidadas
- Prioridade de busca: `CNPJ` > `IM`.
- Se ambos vierem, usar CNPJ e manter IM como apoio de validação.
- Se nenhum vier preenchido, status `ERRO_DADOS`.
- Em caso de múltiplos itens na segunda tela, escolher por correspondência de `IMPOSTO` + `VENCIMENTO`; se ambíguo, registrar `ERRO_SISTEMA` com detalhe.
- Nome final do arquivo (exemplo):
  - `TFE - 12345678000199 - 16-03-2026 - 51,66.pdf`

---

## 11) Critérios de aceite do MVP
- Processar planilha em lote sem intervenção para casos padrão.
- Salvar PDF com nomenclatura correta.
- Gerar planilha final com status e motivo por linha.
- Permitir reprocessar somente erros.
- Produzir logs rastreáveis por linha.

---

## 12) Próximos passos (pós-MVP)
- Painel web para operação (upload, execução e download de resultados).
- Fila assíncrona para alto volume.
- Modo semiassistido para validação anti-robô mais rígida.
- Assinatura digital e trilha de auditoria completa.

---

## 13) Como abrir no VS Code e compartilhar com o time

### 13.1 Abrir o projeto localmente no VS Code
No terminal, dentro da pasta do projeto:

```bash
code .
```

Se o comando `code` não existir, no VS Code pressione `Ctrl+Shift+P` e execute:
- `Shell Command: Install 'code' command in PATH`

### 13.2 Publicar no GitHub (ou GitLab)
Com o repositório remoto já criado:

```bash
git remote add origin <URL_DO_REPOSITORIO>
git push -u origin work
```

Depois, qualquer pessoa pode clonar e abrir no VS Code:

```bash
git clone <URL_DO_REPOSITORIO>
cd <NOME_DA_PASTA>
code .
```

### 13.3 Fluxo recomendado para versionamento do bot
- Criar branch por funcionalidade (ex.: `feat/automacao-consulta`).
- Fazer commits pequenos e descritivos.
- Abrir PR com:
  - escopo da automação implementada,
  - evidências (logs/screenshot),
  - status dos testes.
