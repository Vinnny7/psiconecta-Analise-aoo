# PsiConecta — AV3 de Análise Orientada a Objetos

**Projeto acadêmico de modelagem:** Sistema de Gestão para Psicólogos com Fila Inteligente de Horários.  
**Instituição:** Centro Universitário Jorge Amado (UNIJORGE) — Ciência da Computação.  
**Disciplina:** Análise Orientada a Objetos (AV3, 2026.2).  
**Professor:** MSC Celso Barreto da Silva.

## Composição inicial da equipe e execução efetiva

- João Vinicius Pereira dos Santos — responsável declarado pela execução integral dos artefatos e pela apresentação individual do vídeo-pitch.
- Nathalia dos Santos Andrade — integrante inicialmente prevista; desistência informada no relatório de participação.
- Raianne Ferreira dos Santos — integrante inicialmente prevista; desistência informada no relatório de participação.

A situação é registrada de acordo com a declaração do responsável, detalhada em `documentacao/Relatorio_Participacao_Individual_PsiConecta.docx`. Segundo esse relato, o professor foi comunicado e autorizou a apresentação individual do vídeo-pitch.

## Objetivo

Especificar e modelar uma plataforma de apoio à gestão de psicólogos, pacientes, vínculos, perfis e permissões, agendas, agendamentos, atendimentos conceituais e auditoria, de forma suficientemente clara para orientar uma futura implementação.

**Este repositório não contém um software funcional.** O objeto desta AV3 é a documentação de requisitos, modelos UML, estrutura de persistência e qualidade.

## Principais funcionalidades modeladas

- Autenticação e controle de acesso conforme os perfis de Administrador, Psicólogo e Paciente.
- Gestão administrativa e vínculos entre pacientes e profissionais.
- Registro de preferências e disponibilidades de horário, consulta de agenda e situação dos agendamentos.
- Fila Inteligente de Horários, que identifica **correspondências possíveis** entre preferências dos pacientes e disponibilidade do psicólogo vinculado — **sem agendamento automático**.
- Atendimentos conceituais e trilhas de auditoria com dados exclusivamente fictícios.

## Artefatos e quantidades no dossiê

- 24 requisitos funcionais; 12 requisitos não funcionais; 21 regras de negócio; 23 casos de uso.
- 13 classes de domínio e serviço; 10 tabelas previstas no modelo relacional.
- Diagramas UML estruturais, comportamentais, de arquitetura, diagrama de contexto e DER.
- Dicionário de dados e mapeamento objeto-relacional; plano de qualidade, normas ISO/IEC e matriz de rastreabilidade.

## Estrutura do repositório

```text
PsiConecta_Repositorio_AV3/
├── README.md
├── documentacao/
│   ├── Dossie_PsiConecta.docx
│   └── Relatorio_Participacao_Individual_PsiConecta.docx
├── diagramas/
│   ├── exportacoes/                 # Arquivos PDF, PNG e SVG já disponíveis
│   └── fontes_editaveis/
│       └── LINKS_LUCID.md           # Links dos arquivos editáveis encontrados
├── apresentacao/
│   └── PsiConecta_Slides_Video_Pitch_AV3.pptx
├── video/
│   └── COMO_ENTREGAR_O_VIDEO.md
└── instrucoes/
    └── CHECKLIST_ENTREGA.md
```

## Como consultar

1. Comece pelo **dossiê**, em `documentacao/Dossie_PsiConecta.docx`.
2. Consulte as imagens/arquivos em `diagramas/exportacoes/` ou abra os diagramas editáveis registrados em `diagramas/fontes_editaveis/LINKS_LUCID.md`.
3. A apresentação de apoio está em `apresentacao/` e o vídeo-pitch deve ser enviado no local definido pelo professor (ver `video/`).
4. O relatório de participação individual está em `documentacao/` e registra a execução integral declarada por João Vinicius e a desistência relatada das demais integrantes.

## Notas importantes antes da entrega

- A cópia do dossiê incluída neste pacote é a versão do documento disponível no histórico da conversa. **Compare com a versão mais atual no Google Docs e substitua, se tiver alterações posteriores.**
- Links de cinco fontes editáveis do Lucid foram localizados. **Confira e acrescente as fontes editáveis das demais figuras**, necessárias para completar o requisito do professor.
- O vídeo-pitch (~7 minutos) é entregue separadamente para evitar armazenar um arquivo grande no GitHub.
- O histórico de versões **começa quando o responsável publica e registra commits reais**. Este pacote não fabrica um histórico retroativo.
- A apresentação individual no vídeo-pitch foi relatada como autorizada pelo professor, apesar de o enunciado geral mencionar dois alunos falando.

## Referências de qualidade

Foram utilizadas como referências de modelagem e avaliação normas como ISO/IEC 25010:2023, ISO/IEC 25019:2023, ISO/IEC/IEEE 29148:2018, ISO/IEC/IEEE 42010:2022, ISO/IEC/IEEE 12207:2026, ISO/IEC 19505-2:2012 e família ISO/IEC 330xx. Referências retiradas, como ISO/IEC 9126 e ISO/IEC 15504, aparecem como históricas, não certificações.

## Estado do projeto

Projeto de **modelagem acadêmica**, com documentação e protótipos conceituais; sem aplicação executável ou banco de dados implantado.

## Como publicar

Consulte [`instrucoes/GUIA_PUBLICACAO_GITHUB.md`](instrucoes/GUIA_PUBLICACAO_GITHUB.md). Este pacote não é um repositório Git ativo até receber um `git init` e commits reais.
