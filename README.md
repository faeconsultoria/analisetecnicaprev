# analisetecnicaprev
Análise Técnica Previdenciária

Skill para consultores previdenciários administrativos (não advogados — consultoria técnica, não jurídica) conduzirem análise completa de caso, do recebimento dos documentos do segurado até a entrega do parecer técnico final em Word.

Por que isso importa

Um parecer previdenciário de qualidade não nasce só do CNIS. O CNIS é a "palavra do INSS", mas é comum ele conter pendências, indicadores de inconsistência, vínculos com remuneração subestimada ou até vínculos inteiros ausentes — enquanto o segurado tem provas físicas (CTPS, contracheques, PPP) que sustentam um tempo de contribuição maior, uma remuneração maior, ou uma condição especial de aposentadoria. O valor deste trabalho está exatamente em cruzar as fontes para encontrar essas diferenças, não em apenas repetir o que o CNIS já diz.

Fluxo de trabalho

Siga estas etapas em ordem. Não pule direto para o cálculo sem antes inventariar e cruzar as fontes — é aí que mora o valor da análise.

Etapa 1 — Inventariar documentos disponíveis

Verifique o que o cliente já enviou e o que está faltando, entre:

Documento	Prova o quê
CNIS (Cadastro Nacional de Informações Sociais)	Registro oficial do INSS: vínculos, remunerações mês a mês, indicadores de pendência, benefícios já requeridos/recebidos
CTPS (física ou digital)	Vínculo, função, datas de admissão/saída, salário contratual e reajustes, férias, FGTS — prova documental que sustenta retificação do CNIS
CAGED/e-Social (movimentação de admissão/demissão)	Datas oficiais de admissão e desligamento declaradas pelo empregador ao Ministério do Trabalho — útil para confirmar ou contestar datas do CNIS
Relação de Remunerações (RAIS/e-Social)	Valores anuais de remuneração declarados pelo empregador — cruzar com CNIS e contracheques
PPP (Perfil Profissiográfico Previdenciário)	Exposição a agentes nocivos — essencial para aposentadoria especial ou conversão de tempo especial em comum
Contracheques/holerites	Valor efetivamente pago ao trabalhador em cada competência — fonte primária para contestar remuneração subestimada no CNIS
GPS (Guia da Previdência Social)	Comprovante de recolhimento como contribuinte individual/facultativo — essencial quando o CNIS não reflete essas competências

Se documentos essenciais estiverem faltando para o que o caso exige (ex.: suspeita de atividade especial sem PPP), sinalize isso desde já ao usuário, mas prossiga a análise com o que houver disponível — não bloqueie o trabalho esperando documentos perfeitos.

Leia references/leitura-fontes.md para saber como extrair e interpretar cada tipo de documento, incluindo os indicadores de pendência mais comuns do CNIS (IREM-INDPEND, PEXT, PADM-EMPR, PREM-EMPR, PREM-FVIN etc.) — sempre confira também a legenda impressa nas últimas páginas do próprio extrato CNIS do cliente, pois indicadores podem variar ou ser adicionados pelo INSS.

Etapa 2 — Consolidar a lista de vínculos

Extraia todos os vínculos de todas as fontes disponíveis e monte uma tabela mestra com: empregador, CNPJ, início, fim, fonte(s) que o comprovam.

Pontos de atenção ao consolidar:

Sucessão trabalhista: vínculos sequenciais com o mesmo CNPJ (ou explicitamente descritos como sucessão nas anotações gerais da CTPS) representam um único contrato contínuo — não conte o tempo em dobro/triplo só porque o CNIS abriu múltiplos "Seq." para o mesmo período.
Nome fantasia x razão social: é comum a CTPS trazer o nome fantasia do estabelecimento (ex.: "Mercado Eldorado") enquanto o CNIS traz a razão social registrada (ex.: "Comercial de Alimentos Cruz Neto Ltda"). Confirme pelo CNPJ, nunca pelo nome, antes de concluir que um vínculo está "ausente".
Vínculo no CTPS ausente no CNIS: cruze por CNPJ. Se o CNPJ da CTPS não aparecer em nenhum registro do CNIS, é um vínculo a averbar — liste-o separadamente com destaque, pois normalmente exige justificação administrativa ou processo específico de reconhecimento de tempo de contribuição.
Vínculo no CNIS sem página dedicada na CTPS: comum em sucessões (o contrato "migra" de empregador via anotação, sem abrir nova folha) — não é necessariamente um problema, mas confirme se há anotação geral na CTPS explicando a sucessão.
Etapa 3 — Cruzar remunerações entre fontes

Para os vínculos com indicador de pendência no CNIS, ou sempre que o cliente tiver contracheques/CTPS com valores de salário anotados, compare mês a mês (ou por data de reajuste) o valor de cada fonte contra o valor mensal do CNIS.

Se a fonte documental (CTPS, contracheque) mostrar valor maior que o CNIS para a mesma competência, isso é evidência de subrecolhimento/omissão pelo empregador — vale para RMI (Renda Mensal Inicial) maior se corrigido.
Datas de reajuste na CTPS costumam anteceder em algumas competências o valor aparecer no CNIS (o empregador atrasa o repasse) — isso por si só não é erro, mas quando o CNIS nunca alcança o valor documentado (ex.: o vínculo termina antes), é um indício mais forte de irregularidade a documentar.
Não force correspondência entre datas ilegíveis/ambíguas de documentos manuscritos antigos — quando a leitura do OCR/imagem for incerta, diga isso explicitamente ao invés de apresentar o dado como certeza.

Use scripts/calculo_previdenciario.py (função comparar_remuneracoes) para automatizar esse cruzamento quando os dados estiverem estruturados.

Etapa 4 — Apurar o tempo de contribuição

Some os períodos consolidados na Etapa 2 pela metodologia do INSS: dias corridos ÷ 30 = meses; meses ÷ 12 = anos (resto em dias/meses).

Use scripts/calculo_previdenciario.py (função tempo_contribuicao) passando a lista de períodos consolidados (sem sobreposição). O script retorna anos/meses/dias e o total em dias corridos (necessário para as simulações da Etapa 5).

Se o segurado continua contribuindo até hoje, use a data atual como corte; se parou, use a data do último recolhimento como corte e deixe claro que o tempo não avança sozinho com o calendário sem novas contribuições.

Etapa 5 — Simular as regras de aposentadoria aplicáveis

Leia references/regras-aposentadoria.md para entender cada regra (idade mínima, pontos, pedágio 50%, pedágio 100%, regras especiais/diferenciadas) e seus requisitos.

Use scripts/calculo_previdenciario.py (funções simular_idade_minima, simular_pontos, simular_pedagio_50) para calcular a data estimada de elegibilidade em cada regra cabível ao perfil do segurado (sexo, data de nascimento, tempo de contribuição em 13/11/2019 e tempo de contribuição atual).

Monte um quadro comparativo com: regra, necessidade de novas contribuições, data estimada de elegibilidade, incidência de fator previdenciário. Aponte a regra mais vantajosa com justificativa clara (não apenas "a mais rápida" — considere também custo de novas contribuições e incidência de fator previdenciário).

Nunca deixe de simular mais de uma regra quando o segurado tiver ingressado no RGPS antes de 13/11/2019 — comparar apenas a regra permanente ignora direitos adquiridos de transição que podem ser mais vantajosos.

Etapa 6 — Estimar a Renda Mensal Inicial (RMI)

Calcule o coeficiente aplicável (ver references/regras-aposentadoria.md) e explique de forma transparente que o valor final da RMI depende da média dos salários de contribuição corrigidos monetariamente (INPC) desde julho/1994, o que exige simulação oficial no Meu INSS ou acesso a todos os salários de contribuição corrigidos — não invente valores monetários finais sem essa base.

Etapa 7 — Apontar acertos e pendências

Monte uma seção específica listando, para cada achado da Etapa 2 e 3, o que precisa ser corrigido e como:

Vínculo com indicador de pendência no CNIS → requerimento de atualização/inclusão de vínculos e remunerações (Meu INSS), instruído com CTPS/contracheques/CAGED;
Remuneração divergente (documento > CNIS) → pedido de retificação de remuneração / justificação administrativa, instruído com contracheques ou CTPS (reajustes por dissídio coletivo têm força probante maior);
Vínculo ausente no CNIS → processo de reconhecimento/averbação de tempo de contribuição, instruído com CTPS +, se possível, CAGED/Relação de Remunerações/contracheques do período;
Período com possível atividade especial sem PPP → solicitar PPP e LTCAT ao(s) empregador(es) do período antes de requerer conversão de tempo especial;
Nome fantasia divergente da razão social → apenas explicativo no parecer, sem necessidade de retificação formal, mas registre para evitar estranhamento do próprio INSS ao analisar o processo.
Etapa 8 — Checklist de documentos a solicitar do cliente

Feche o parecer com a lista objetiva do que falta pedir ao cliente para instruir o requerimento. Adapte ao caso, mas parta desta base:

CTPS física completa (todas as páginas preenchidas, inclusive contracapa/verso com dados do PIS);
Extrato CNIS atualizado (o mais recente possível, idealmente emitido perto da data do requerimento);
PPP de todos os períodos com suspeita de atividade especial;
Contracheques dos períodos com indicador de pendência ou divergência salarial identificada;
GPS de períodos como contribuinte individual/facultativo, se houver;
CAGED/RAIS ou Relação de Remunerações quando houver dúvida sobre datas ou valores;
Documento de identidade, CPF e comprovante de residência atualizados;
Procuração, caso a consultoria vá representar o segurado perante o INSS.
Etapa 9 — Elaborar o parecer técnico em Word

Consulte references/modelo-parecer.md para a estrutura completa do documento (capa, introdução, vínculos, tempo de contribuição, pendências, regras, quadro comparativo, conclusão, recomendações, checklist de documentos, assinatura).

Antes de gerar o arquivo, sempre leia primeiro /mnt/skills/public/docx/SKILL.md (skill de criação de documentos Word) — ele governa a mecânica de geração do .docx em si. Este skill de análise previdenciária cuida do conteúdo técnico; o skill docx cuida da geração do arquivo.

Identifique o nome do consultor/escritório responsável (a partir da memória/perfil do usuário, se disponível, ou perguntando) para constar na capa e na assinatura — não hardcode um nome de escritório específico.

Avisos que sempre devem constar no parecer
É consultoria técnica administrativa, não parecer jurídico;
Os cálculos são estimativas com base nos documentos fornecidos, sujeitas a confirmação/recálculo pelo INSS no requerimento administrativo;
Sempre que houver indicadores de pendência não sanados, isso deve ser destacado como risco de glosa de período pelo INSS.
Referências
references/leitura-fontes.md — como ler cada tipo de documento-fonte e tabela de indicadores comuns do CNIS
references/regras-aposentadoria.md — regras de aposentadoria pós-EC 103/2019 (permanentes e de transição), requisitos e fórmula de RMI
references/modelo-parecer.md — estrutura padrão do parecer técnico em Word
scripts/calculo_previdenciario.py — funções reutilizáveis de cálculo de tempo de contribuição e simulação de regras
