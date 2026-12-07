# O que o Elite 360 substitui hoje (verificado em 2026-12-06)

Regra do Neto (2026-12-06 23:46): a página pode mostrar o nível do sistema pelo que ele substitui, nomeando só FUNÇÕES, nunca marcas de concorrentes nem preços de outros. Só entra o que funciona de verdade hoje; item guiado ganha benefício honesto, sem prometer automação ao vivo.

## Evidências-base (2026-12-06)

- `/api/health` ao vivo: supabase, youtube, transcricao, stock = true; fal, runway, llm, metaToken, googleOAuth, whatsapp, push, sms = false.
- Suítes do sistema rodadas nesta verificação: pr6-pr19 verdes (2.075 asserções na reconciliação do PR 19; pr14 com 4 falhas pré-existentes de data, idênticas na main).
- Conferência Em breve do mesmo dia: `ajustes-em-breve-2026-12-06.md` (estados por integração).

## Mapa: função substituída → o que o Elite 360 faz hoje → estado

| Substitui (função) | No Elite 360 hoje | Estado | Evidência |
|---|---|---|---|
| Planilha de leads e caderno de follow-up | CRM com funil, temperatura, resgate de leads parados, lembretes e próxima ação | Funciona | CRM/Leads nas suítes pr14/pr15; dados isolados por login (Supabase) |
| Calculadora de meta e ponto de equilíbrio | Meta diária, ponto de equilíbrio, pró-labore e índice de saúde calculados dos registros | Funciona | pr14/pr15 (BI, break-even) |
| Relatório de números montado à mão | BI com LTV, CAC, tempo até fechar e conversão por origem; relatório mensal em PDF e resumo falado | Funciona | pr15 (biNegocio, relatório) |
| Agenda de papel e confirmações manuais | Agenda do sistema com compromissos, lembretes e página de agendamento do cliente | Funciona (agenda) / Guiado (página pública espera banco) | pr15 (agenda, vitrine, reserva); SQL agendamento-publico pendente |
| Criador de artes avulso | Editor de arte em canvas com a marca da empresa, fotos e sons gratuitos, post pronto para baixar | Funciona | health stock=true; editor com camadas e rodapé da empresa (pr9/pr14) |
| Banco de imagens pago | Fotos e sons livres (Unsplash, Pixabay, Openverse) dentro do editor | Funciona ao vivo | health stock=true; chaves validadas |
| Calendário de conteúdo improvisado | Planejador com calendário, legendas, hashtags, carrossel, Stories de 7 dias e Reels cronometrado, na linguagem do nicho | Funciona | pr8/pr15/pr18 (conteúdo + vocabulário por nicho) |
| Respondedor de avaliações no improviso | Cole a avaliação e receba 3 respostas prontas no tom certo para aprovar e colar | Funciona (guiado) | pr7/pr15 (respostas); puxada ao vivo espera OAuth Google |
| Pesquisa de concorrentes na mão | Biblioteca de Anúncios em modo guiado, vídeos que viralizaram (YouTube) e busca de empresa por CNPJ e CEP | Funciona ao vivo (YouTube/CNPJ) / Guiado (anúncios) | health youtube=true; BrasilAPI 200; token Meta pendente |
| Prospecção no escuro | Prospecção ativa com alvos e sinais do nicho, mensagem pronta para aprovar e consulta de empresa por CNPJ | Funciona (guiado) | pr7/pr17/pr18 (prospecção + CNPJ) |
| Proposta montada do zero | Construtor de oferta com piso de preço calculado, comprador simulado e proposta em slides | Funciona | pr16 (oferta, proposta) |
| Site institucional caro e lento | Construtor de site em um arquivo, com auditoria de busca e de conversão e páginas por cidade | Funciona | pr16 (site) |
| Transcrição de reunião na mão | Transcrição de áudio e vídeo e notas de reunião virando decisões e tarefas | Funciona ao vivo | health transcricao=true (Deepgram); pr15 (notas→tarefas) |
| Lembretes esquecidos | Automações sem programação: sequências de boas-vindas, nutrição e reconquista com aprovação | Funciona | pr15 (automações) |
| Equipe de marketing improvisada | Diretor de Marketing com 15 agentes governados que preparam rascunhos para aprovação, com recibo do que leram | Funciona (guiado sem chave de IA) | pr15/pr16/pr19 (agentes, ferramentas de leitura) |
| Roteiro de vídeo no achismo | Estúdio de vídeo com spec editável, biblioteca de 10 estilos de animação com identidade travada e canal sem aparecer | Funciona (spec) / Guiado (geração) | pr15/pr16 (spec, estilos); fal=false |
| Ferramentas espalhadas sem dono | Tela "O que está ligado": cada conexão com estado real, catálogo governado somente leitura primeiro | Funciona | pr16/pr19 (catálogo, health) |

## O que NÃO entra na seção (ainda não funciona ao vivo)

Atendimento automático no WhatsApp, respostas automáticas de avaliações, postagem automática, cobrança automática, gestor de tráfego, atendente de voz, imagem/vídeo gerados por IA ao vivo, leads caindo sozinhos dos anúncios. Todos seguem em "O que vem por aí" como benefício, sem dizer o que falta.

## Texto da seção (página de vendas)

Título: "Um sistema só no lugar de várias ferramentas soltas"
Subtítulo: "O que hoje você faz em planilha, caderno, aplicativo solto e improviso, o Elite 360 organiza em um lugar só, com governança: nada é enviado, publicado ou pago sem a sua aprovação."

Cartões (função → benefício):
1. Planilha de leads → CRM com funil, resgate e próxima ação de cada lead.
2. Calculadora de meta → Ponto de equilíbrio e meta diária calculados dos seus números.
3. Relatório montado à mão → BI com LTV, CAC e conversão por origem, em PDF e resumo falado.
4. Editor de artes avulso → Artes prontas com a sua marca, fotos e sons gratuitos.
5. Calendário de conteúdo improvisado → Calendário, legendas e carrosséis na linguagem do seu nicho.
6. Avaliação respondida no improviso → Três respostas prontas no tom certo, para você aprovar.
7. Proposta do zero → Oferta com piso de preço e proposta em slides.
8. Site caro e lento → Página de vendas montada no sistema, com auditoria de busca.
9. Reunião que se perde → Transcrição e notas virando tarefas com responsável.
10. Lembrete esquecido → Automações de boas-vindas, nutrição e reconquista com a sua aprovação.
11. Equipe de marketing improvisada → Diretor e agentes que preparam tudo para você aprovar.
12. Ferramentas espalhadas → Tudo em um lugar só, com a tela do que está ligado mostrando o estado real.
