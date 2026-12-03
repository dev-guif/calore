# Plano: App do paciente · Núcleo Calore

Versão 1 · 03/12/2026 · Material de proposta (o cliente ainda não fechou)
Design system e protótipos: `app-design/`
Página de apresentação: `proposta/proposta-app-calore.html`

Base técnica: a mesma arquitetura do Ampliase (`~/Documents/GitHub/ampliase/docs/PLANO.md` §3 e `mobile/`), adaptada para um app B2B de clínica, sem IA e sem venda dentro do app.

---

## 1. Produto

App gratuito para os pacientes do Núcleo Calore (idosos) e suas famílias, pago pela clínica. Três públicos:

- **Paciente:** rotina do dia, remédios com lembrete, atividade guiada, próxima consulta, falar com a equipe, ajustes de letra e leitura.
- **Família:** acompanha remédios e o dia, só o que o paciente autorizar.
- **Equipe do Núcleo:** painel web para cadastrar pacientes, remédios, atividades, consultas e ver a adesão.

Não é prontuário, não é telemedicina e não faz diagnóstico. A clínica continua usando o sistema de agenda/prontuário que já tem.

## 2. Arquitetura (herdada do Ampliase)

| Camada | Ampliase | Calore |
|---|---|---|
| App | React Native + Expo SDK 58 + Expo Router + TS strict, Zustand, camada de dados por interfaces (`src/data`: mock → supabase) | Igual. Reaproveita a estrutura de `mobile/` (`src/ui`, `src/theme`, `src/data`, `src/domain`, `src/store`) |
| Builds | EAS Build/Submit (sem Mac) | Igual + **EAS Update** para correções sem passar pela loja |
| Backend | Supabase: Auth, Postgres com RLS, Edge Functions, Storage | Igual, **região São Paulo (sa-east-1)**, `clinic_id` em todas as tabelas |
| Pagamentos | RevenueCat + assinatura nas lojas | **Não tem.** A clínica paga por contrato; sem taxa de loja |
| IA | Edge Function `chat` + Claude | **Não tem no MVP.** Fica para a fase 3 (assistente por voz) |
| Painel | Painel do Roberto | **Painel da equipe** (web, React + Vite + Supabase JS, tipos gerados do banco), hospedado no Cloudflare Pages |
| n8n | Só bastidores | Só bastidores: relatório semanal de adesão por e-mail para a clínica |
| Backup | GitHub Actions noturno | Igual |

Peças novas do Calore:

- **Lembretes de remédio locais** (`expo-notifications` agendadas no aparelho): tocam mesmo sem internet. O servidor só sincroniza a lista. No Android, pedir permissão de alarme exato e orientar sobre economia de bateria (Xiaomi, Samsung).
- **Ler em voz alta** com `expo-speech` (voz do próprio aparelho, sem custo).
- **Acesso sem senha para o idoso:** a equipe cadastra o paciente no painel e gera um **código/QR de ativação**; o app é ativado na própria clínica e a sessão fica salva (`expo-secure-store`). Família entra por convite (link + código por e-mail). Sem SMS no MVP (sem custo por mensagem).
- **Papéis com RLS:** `patient`, `family` (com permissões por item: remédios, humor, atividades, consultas), `staff`, `admin`. O paciente liga e desliga o que a família vê.
- **Rotinas no servidor** (`pg_cron` + Edge Function): dose não marcada há X min → push para a família (fase 2); lembrete de consulta na véspera.
- **Auditoria:** tabela `audit_log` para acessos da equipe e da família a dados de saúde.

Tabelas iniciais: `clinics`, `profiles`, `patients`, `family_links`, `staff`, `consents`, `medications`, `medication_schedules`, `dose_logs`, `mood_checkins`, `activities`, `activity_assignments`, `activity_logs`, `appointments`, `appointment_prep_items`, `devices` (tokens de push), `audit_log`. Fase 2: `posts`, `comments`, `reactions`, `events`, `threads`, `messages`, `documents`.

## 3. Roadmap

Calendário de exemplo, com contrato assinado até 18/12/2026:

| Fase | Datas | Entrega |
|---|---|---|
| 0 · Preparação | 04/01–15/01/2027 | Contrato, D-U-N-S e contas de loja no CNPJ da clínica, Supabase em SP, teste dos protótipos com 5 pacientes reais |
| 1 · MVP | 18/01–07/05/2027 (16 semanas) | Fundação (3 sem) · Núcleo do paciente (6 sem) · Família + painel (4 sem) · Beta fechado com 15–20 pacientes (3 sem) |
| Lojas | 10/05–21/05/2027 | Revisão Apple/Google e lançamento (~meados de maio) |
| 2 · Comunidade e equipe | jun–ago/2027 | Comunidade moderada, mensagens com a equipe, alerta de dose para a família, receitas e documentos, biblioteca de vídeos, indicadores |
| 3 · Integrações | 2º sem./2027 em diante | Integração com o sistema de agenda/prontuário, teleconsulta, assistente por voz com IA, wearables |

**MVP (fase 1):** ativação por código/QR, início com humor do dia, remédios (lembrete, marcar/desmarcar, histórico, foto da caixa), atividade do dia (texto + vídeo/áudio), próxima consulta (o que levar, confirmar presença, como chegar), falar com o Núcleo (ligar/WhatsApp da clínica), letra e leitura (3 tamanhos, alto contraste, ler em voz alta), visão da família (convite, permissões, remédios e humor do dia), painel da equipe, LGPD (consentimento, exportar e excluir conta), publicação.

## 4. Esforço

### Fase 1 · MVP

| Módulo | h |
|---|---|
| Validação dos protótipos com pacientes e ajustes de UX | 16 |
| Setup (Expo, EAS, Supabase SP, ambientes, CI, Sentry) | 12 |
| Acesso: código/QR, sessão, papéis, exclusão de conta | 24 |
| Acessibilidade transversal (tamanho de letra, contraste, leitor de tela, ler em voz alta) | 20 |
| Início + humor do dia | 12 |
| Remédios: lembretes locais, marcar, histórico | 40 |
| Atividade do dia | 16 |
| Consultas | 16 |
| Falar com o Núcleo | 6 |
| Visão da família: convite, permissões, painel | 28 |
| Painel web da equipe | 56 |
| Backend: banco, RLS, Edge Functions, push, cron, auditoria | 32 |
| Privacidade/LGPD no app | 12 |
| QA em aparelhos reais (incluindo Android de entrada) + beta | 32 |
| Publicação nas lojas | 16 |
| Gestão e reuniões | 20 |
| Reserva 15% | 54 |
| **Total** | **412 → 410** |

Economia frente ao Ampliase (460 h): design system e protótipos já prontos, sem assinatura, sem IA, sem verificação de idade. Acréscimo: painel da equipe maior, família e acessibilidade.

### Fase 2

Comunidade moderada 48 · Mensagens com a equipe 40 · Alerta de dose para a família 16 · Receitas e documentos 20 · Biblioteca de vídeos 20 · Indicadores para a clínica 20 · QA/gestão 30 · Reserva 26 → **220 h**

## 5. Custos mensais (pagos pela clínica)

US$ 1 = R$ 5,50 (dólar entre R$ 5,40 e 5,60 em 01/12/2026).

| Item | US$ | R$/mês |
|---|---|---|
| Supabase Pro (inclui 100 mil usuários ativos, 8 GB de banco, 100 GB de arquivos) | 25 | 138 |
| Expo EAS Starter (builds e atualizações) | 19 | 105 |
| Apple Developer (US$ 99/ano) | 8,25 | 45 |
| Google Play (US$ 25, uma vez) | — | — |
| Painel (Cloudflare Pages), push (Expo), voz (aparelho), e-mail transacional (cota grátis), Sentry (cota grátis), backup (GitHub Actions) | 0 | 0 |
| **Total** | **~52** | **~R$ 290** |

Não muda com o número de pacientes até alguns milhares. Sem taxa de loja (o app é gratuito). Opcional: WhatsApp Business API para avisos (cobrança por conversa, a cotar).

## 6. Propostas

Valor-hora de referência: R$ 120 (o mesmo do Ampliase).

**A · Projeto fechado:** MVP R$ 49.200 (410 h). 30% na assinatura (R$ 14.760) e 70% em 3 marcos de R$ 11.480 (fundação, núcleo do paciente, lançamento). Fase 2 orçada à parte: R$ 26.400. Manutenção opcional: R$ 1.800/mês (até 12 h). Infra (~R$ 290/mês) paga direto pela clínica. Garantia de 60 dias. Código e dados 100% da clínica após a quitação.

**B · App como serviço (24 meses):** entrada de R$ 15.000 + R$ 3.900/mês por 24 meses. Inclui MVP, fase 2 (a partir do mês 7), infra, publicação, manutenção e suporte (até 10 h/mês). Contas de loja no CNPJ da clínica. Saída antecipada: saldo de 50% das mensalidades restantes. Código transferido ao fim dos 24 meses.

Desembolso em 24 meses (MVP + fase 2 + manutenção a partir do lançamento + infra): A ≈ R$ 118 mil · B ≈ R$ 108,6 mil. A clínica paga menos no início com B; com A ela é dona do código logo.

## 7. Premissas

- Cadastro dos pacientes, remédios e atividades feito pela equipe no painel (sem integração no MVP).
- Conteúdo das atividades (textos, vídeos, áudios) fornecido pela clínica.
- Termos de uso e política de privacidade redigidos pelo advogado da clínica; o desenvolvimento implementa.
- Contas Apple e Google no CNPJ do Núcleo Calore (Apple exige pessoa jurídica para apps de saúde).
- iOS 16+ e Android 9+, português, celular (sem tablet otimizado).
- Fotos reais só com autorização de imagem; as dos protótipos são do vídeo da marca.
- Fonte Artiflex Hand só se a licença permitir uso em app; senão, Marcellus/Sora.
- Preços válidos por 30 dias; dólar a R$ 5,50.

## 8. Riscos

| Tema | Risco | Ação |
|---|---|---|
| LGPD: dado de saúde é dado sensível | Médio | Consentimento explícito, RLS, auditoria, dados em SP, exportar/excluir, encarregado (DPO) indicado pela clínica |
| Adesão dos idosos | Alto | Ativação presencial na clínica, teste com pacientes na fase 0, uma ação por tela |
| Lembrete que não toca (Android com economia de bateria) | Médio | Alarme local exato, tela de ajuda por marca de celular, teste em aparelhos baratos |
| Privacidade dentro da família | Médio | O paciente decide o que compartilha; a família nunca vê mensagens com a equipe |
| Comunidade (fase 2) | Médio | Moderação pela equipe antes de publicar |
| Revisão das lojas (saúde) | Baixo | Conta de organização, declaração de app de saúde no Google Play |

## 9. Perguntas para o Núcleo

1. Quantos pacientes no primeiro ano? · 2. Quem da equipe vai usar o painel? · 3. Que sistema de agenda/prontuário usam hoje? · 4. Quem produz as atividades (fisioterapeuta, educador físico)? · 5. O que a família pode ver por padrão? · 6. Quem age quando um remédio não é tomado? · 7. Querem WhatsApp no lugar do telefone? · 8. CNPJ, D-U-N-S e advogado · 9. Comunidade: quem modera? · 10. Licença da Artiflex Hand.

---

### Notas internas (só para o dev, não vão para o cliente)

- **Capacidade:** o Ampliase ocupa você até 15/03/2027. O calendário acima já coloca o MVP em 16 semanas (~26 h/semana) por isso. Se fechar os dois em paralelo, de janeiro a meados de março a carga soma; não prometa prazo menor.
- **Opção B:** R$ 108,6 mil − infra (~R$ 7 mil) para ~630 h de desenvolvimento + ~200 h de manutenção dá ~R$ 122/h, perto da A (~R$ 128/h), mas o caixa entra mais devagar e você financia a fase 2. Defina no contrato: reajuste anual (IPCA), limite de horas de mudança, o que é bug x funcionalidade nova, e o que acontece se a clínica cancelar antes do lançamento.
- **Multi-clínica:** o banco já nasce com `clinic_id`. Se o Núcleo aceitar, negocie no contrato o direito de reutilizar o código-base genérico (sem a marca nem dados do Calore) para outras clínicas de geriatria. Isso vira produto.
- A base do Ampliase reduz o risco técnico (RN/EAS/lojas já percorridos), mas o painel web é novo; a reserva de 15% cobre.

## Fontes

- Dólar (01/12/2026): https://economicnewsbrasil.com.br/2026/12/01/cotacao-dolar-em-dezembro-juros-ajuste-fiscal/ · https://bpmoney.com.br/mercado/cambio/dolar-hoje-sobe-trabuco-febraban-01-12-2026/
- Supabase: https://supabase.com/pricing
- Expo EAS: https://expo.dev/pricing · https://docs.expo.dev/billing/plans/
- Custos e decisões do Ampliase: `~/Documents/GitHub/ampliase/docs/PLANO.md` (§0, §3, §7, §9)
