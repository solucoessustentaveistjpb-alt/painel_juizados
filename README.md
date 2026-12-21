# Painel Gestão Unificado 4.0 – Juizados (TJPB)

Painel estático de página única para apoiar a gestão do Cartório Unificado dos Juizados Especiais Cíveis da Capital e de Cabedelo (TJPB). Reúne consulta de processos por dígito e subdígito, agenda gerencial, quadro da equipe, unidades, salas de audiência virtuais e atalhos para sistemas institucionais.

## Acesso

- Publicado: [https://solucoessustentaveistjpb-alt.github.io/painel_juizados/](https://solucoessustentaveistjpb-alt.github.io/painel_juizados/)
- Uso local: abra o arquivo `index.html` em um navegador moderno. A página carrega bibliotecas pela internet (estilos, ícones, planilhas e gráficos).

O painel abre com uma tela de acesso. Depois de entrar, use o menu lateral para navegar entre as seções. O botão de tema alterna o modo claro e o modo escuro.

## Principais funcionalidades e como usar

### Visão geral
- Atalho para o ponto remoto no ADM-RH.
- Alertas gerenciais na tela inicial.
- Campo de assistente operacional, com perguntas rápidas sobre subdígito, teletrabalho e token digital.

### Agenda gerencial
- Cadastro de tarefas com título, descrição, prazo, prioridade e categoria.
- Filtros: todas, pendentes e cumpridas.
- Marcação de cumprimento com data, reabertura e exclusão.

### Processos e produtividade
- Consulta individual, em lote (texto colado) ou por planilha `.xlsx`, `.xls` ou `.csv`.
- Classificação pelo número CNJ (dígitos imediatamente anteriores ao hífen) para indicar o servidor responsável, inclusive nas subdivisões de final 9 e final 2.
- Exportação do resultado em Excel ou CSV e cópia da listagem.
- Motor de auditoria: importação de relatório do PJe (texto com cabeçalho ou planilha), distribuição por dígito, conferência de totais e comparação com uma planilha mais recente para ver processos que avançaram ou continuam pendentes.
- Meta de prazo, calendário, salvamento e carregamento de sessões por data, histórico, consulta de responsável e exportação da auditoria em `.xlsx`, `.ods` ou `.csv`.

### Equipe, unidades e salas
- Quadro de atribuições por dígito e subdígito.
- Fichas do 1º ao 10º Juizado Especial Cível (gabinete, assessores, juízes leigos e estágio).
- Salas de audiência virtuais com horário e link do Google Meet.

### Admin, sistemas e manual
- Atalhos para sistemas do TJPB, ferramentas de IA e pesquisa, Google Workspace, suporte de TI e DataJud.
- Modelos de prompts para redação forense, com botão de cópia.
- Manual técnico-operacional com a regra de subdígito.

## Onde os dados ficam salvos

O painel funciona no navegador. Parte dos dados fica no `localStorage` do computador usado:

- preferência de tema (`painel_tema`);
- lista da agenda gerencial (`painel_tarefas_lista`);
- sessões do motor de auditoria, uma por data (`painel_sessao_AAAA-MM-DD`).

Esses dados permanecem no navegador em que foram gravados. Outro computador, outro navegador ou a limpeza do armazenamento do site fazem as informações locais deixarem de aparecer.

Na barra lateral:

- **Fazer Backup Geral** baixa um arquivo JSON com os dados cadastrados das unidades.
- **Restaurar Backup** permite escolher um arquivo `.json` e valida se o conteúdo é um JSON válido.
- **Limpar Dados do Painel** restaura a agenda inicial.

A importação e a exportação de planilhas ocorrem nas telas de processos: leitura de `.xlsx`, `.xls` e `.csv`, e download de resultados em Excel, CSV ou ODS, conforme o módulo.

Os campos das fichas de unidades e salas são preenchidos na página e ficam apenas na sessão atual do navegador.

## Estrutura principal de arquivos

| Arquivo | Função |
| --- | --- |
| `index.html` | Painel completo (interface, estilos e lógica) |
| `README.md` | Esta documentação |
| `.nojekyll` | Evita o processamento Jekyll no GitHub Pages |
| `.github/workflows/static.yml` | Publica o conteúdo estático no GitHub Pages |

## Como atualizar

1. Altere o projeto em uma branch.
2. Abra um Pull Request para a `main`.
3. Depois do merge na `main`, o workflow de GitHub Pages publica a nova versão.

O endereço publicado permanece:

[https://solucoessustentaveistjpb-alt.github.io/painel_juizados/](https://solucoessustentaveistjpb-alt.github.io/painel_juizados/)
