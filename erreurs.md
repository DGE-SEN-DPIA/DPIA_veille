# Journal d'erreurs — Veille IA & Souveraineté

> Format : date | étape | description | statut

---

## 31/07/2026

| Date | Étape | Description | Statut |
|------|-------|-------------|--------|
| 31/07/2026 | Envoi Tchap (étape 4) | `scripts/send_tchap.py` a terminé avec exit code 1. Avertissements "Megolm session missing" normaux (bot dans une room chiffrée existante). L'envoi effectif du message `send_text_message` n'a pas pu être confirmé. Note complète (16 292 car.) et version tronquée (<10 000 car.) toutes deux tentées. | Non résolu — commit repo `cc13ddd` sur `main` est la source de vérité. À rediagnostiquer lors de la prochaine session. |

---

## 21/08/2026

| Date | Étape | Description | Statut |
|------|-------|-------------|--------|
| 21/08/2026 | Envoi Tchap (étape 4) | `scripts/send_tchap.py` a terminé avec les mêmes avertissements "Megolm/Olm session missing" que le 31/07. Aucun Python Exception ni message d'erreur d'envoi explicite dans la sortie. Statut d'envoi non confirmé — comportement identique au pattern documenté le 31/07. | Non résolu (problème persistant) — commit repo `fb2d684` sur `main` est la source de vérité. Note complète disponible à https://github.com/DGE-SEN-DPIA/DPIA_veille/blob/main/veilles/2026-08-21.md |

---

## 24/08/2026

| Date | Étape | Description | Statut |
|------|-------|-------------|--------|
| 24/08/2026 | Envoi Tchap (étape 4) | `scripts/send_tchap.py` a terminé avec les mêmes avertissements "Megolm/Olm session missing" (2 401 lignes, aucun Python Exception ni confirmation d'envoi). Pattern identique aux 31/07 et 21/08 — problème persistant non résolu. | Non résolu — commit repo `b2eab34` sur `main` est la source de vérité. Note disponible à https://github.com/DGE-SEN-DPIA/DPIA_veille/blob/main/veilles/2026-08-24.md |

---

*Créé le 31/07/2026*
| 08/10/2026 | Envoi Tchap (étape 4) | `send_tchap.py` : ModuleNotFoundError: No module named 'nio' (setup_tchap.sh sans effet). Pas de relance (règle). | Non résolu — note sur main : veilles/2026-10-08.md |
| 09/10/2026 | Envoi Tchap (étape 4) | `send_tchap.py` : ModuleNotFoundError: No module named 'nio' (identique au 08/10). Pas de relance (règle). | Non résolu — note sur main : veilles/2026-10-09.md |
| 13/10/2026 | Sources directes | openai.com/news : HTTP 403 ; presscorner Commission : page vide au fetch. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 14/10/2026 | Sources directes | openai.com/news et sifted.eu/articles/nvidia-european-investments : HTTP 403 ; PitchBook (2 emails) : corps illisible ; Tier B/C (watchlist) non balayés ce jour. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 15/10/2026 | Sources directes | openai.com/news : HTTP 403 ; PitchBook (2 emails) sans fait exploitable ; Tier B/C non balayés. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 16/10/2026 | Sources directes | openai.com/news et sifted.eu : HTTP 403 ; PitchBook sans fait exploitable ; Tier B/C non balayés. Git : push sur branche désignée claude/gracious-thompson-236mq5 (consigne session) et non main. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 19/10/2026 | Sources directes | openai.com non balayé (403 récurrent) ; Sifted web/Commission non balayés ; PitchBook (4 emails) sans fait exploitable ; Tier B/C hors Meta non balayés. Git : push sur branche désignée claude/gracious-thompson-oqmayb (consigne session) et non main. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 20/10/2026 | Sources directes | openai.com/news et sifted.eu : HTTP 403 ; PitchBook sans fait exploitable ; Tier B/C non balayés (hors Meta). Git : push sur branche désignée claude/gracious-thompson-4tovzc (consigne session) et non main. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 21/10/2026 | Sources directes | openai.com/news et sifted.eu (articles) : HTTP 403 ; DeepMind blog non balayé ; PitchBook sans fait exploitable ; Tier B/C non balayés. Git : push sur branche désignée claude/gracious-thompson-xo38p1 (consigne session) et non main. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 22/10/2026 | Sources directes | openai.com/news et sifted.eu (articles) non balayés (403 récurrent) ; blog NVIDIA sans billets du 21-22/10 (keynote GTC Berlin non couverte) ; PitchBook sans fait exploitable ; Tier B/C non balayés. Git : push sur branche désignée claude/gracious-thompson-zmg6by (consigne session) et non main. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 23/10/2026 | Sources directes | openai.com/news et sifted.eu (articles) non balayés (403 récurrent) ; keynote GTC Berlin non documentée (blog NVIDIA sans billet) ; PitchBook sans fait exploitable ; Tier B/C non balayés. Git : push sur branche désignée claude/gracious-thompson-8u3orb (consigne session) et non main. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 26/10/2026 | Sources directes | openai.com/news, sifted.eu, cnbc.com : HTTP 403 ; page Commission sans contenu ; PitchBook sans fait exploitable ; Tier B/C non balayés. Git : session sur branche claude/nifty-faraday-w4e7zb, push main selon consigne du prompt. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 27/10/2026 | Sources directes | openai.com/news : HTTP 403 ; DeepMind blog sans jours affichés ; blog NVIDIA sans billet postérieur au 22/10 ; PitchBook sans corps lisible ; S-1 Anthropic non confirmé par recherche web ; Tier B/C non balayés. Git : session sur branche claude/nifty-faraday-qos0er, push main selon consigne du prompt. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 28/10/2026 | Sources directes | openai.com/news non balayé (403 récurrent) ; PitchBook sans corps lisible ; S-1 SEC non consulté directement (chiffres via reprises) ; Tier B/C non balayés. Git : push main selon consigne du prompt. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 29/10/2026 | Sources directes | openai.com/news et sifted.eu : HTTP 403 ; page Mistral/NVIDIA/DeepMind sans nouveauté datée ; PitchBook sans corps ; Genie 4 non retrouvé en recherche web ; Tier B/C non balayés. Git : branche session claude/nifty-faraday-45ghvl, push main selon consigne. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 30/10/2026 | Sources directes | openai.com/news, sifted.eu (articles), PitchBook non balayés ; « Le Chonk » : page tronquée (licence/benchmarks non lus) ; Fractile 540 M£ non confirmé en recherche web ; Tier B/C non balayés. Git : push main selon consigne du prompt. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 02/11/2026 | Sources directes | openai.com/news non balayé (403 récurrent) ; DeepSeek model card primaire non consultée ; Mithril non confirmé sur anthropic.com ; DeepMind blog sans jours affichés ; Tier B/C non balayés. Git : session sur branche claude/nifty-faraday-zxm6lg, push main selon consigne du prompt. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 03/11/2026 | Sources directes | openai.com/news non balayé ; Tier B/C non balayés ; article TechCrunch RSI non lu ; EDGAR non consulté. Branche session claude/nifty-faraday-dwrhic, push main selon consigne. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 04/11/2026 | Sources directes | openai.com/news non balayé ; Tier B/C non balayés ; articles CNBC/TechCrunch/WSJ non lus directement ; aucune requête web ; EDGAR non consulté. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 05/11/2026 | Sources directes | openai.com/news non balayé ; Tier B/C non balayés ; EDGAR non consulté ; DeepMind sans jours affichés ; DeepSeek/Huawei et Revolut : sources secondaires seulement. Git : session sur branche claude/nifty-faraday-9lkkyd, push main selon consigne du prompt. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 06/11/2026 | Sources directes | openai.com/news non balayé ; Tier B/C non balayés ; PitchBook sans corps lisible ; page Mistral Studio : résumé seulement ; poids Kimi K3.1 Pro non confirmés sur HF. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 09/11/2026 | Sources directes | openai.com/news HTTP 403 ; Tier B/C non balayés ; NVIDIA AI Day Seoul page détail HTTP 500 ; PitchBook/TTY non exploités. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 10/11/2026 | Sources directes | openai.com/news non balayé ; Tier B/C non balayés ; TechCrunch/NYT/WSJ lus par titres ; page Anthropic 5.2 lue par résumé automatique ; PitchBook sans corps lisible. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 11/11/2026 | Sources directes | sifted.eu HTTP 403 ; openai.com/news non balayé ; DeepMind non balayé ; Tier B/C non balayés ; page roadshow Anthropic lue par résumé automatique ; PitchBook sans corps lisible ; aucune requête web. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 12/11/2026 | Sources directes | openai.com/news, DeepMind, sifted.eu non balayés ; Tier B/C non balayés ; PitchBook sans corps lisible ; entrée Anthropic du 12/11 sans titre ; Fractile : montant 540 M£ non confirmé par source primaire ; page Claude Sheets non lue. Git : branche session claude/nifty-faraday-5s6n6l, push main selon consigne du prompt. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 13/11/2026 | Sources directes | openai.com/news, DeepMind, sifted.eu non balayés ; Tier B/C non balayés ; PitchBook sans corps lisible ; Agile Robots/Uforce : newsletter Sifted seule ; date exacte de la démission NVIDIA (8-K non lu en entier). Git : push main selon consigne du prompt. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 16/11/2026 | Sources directes | openai.com/news HTTP 403 ; DeepMind, sifted.eu non balayés ; Tier B/C non balayés ; PitchBook sans corps lisible ; pricing IPO Anthropic via médias secondaires ; statut omnibus IA non confirmé. | Non résolu — Dernier check OpenAI laissé au 12/10 |

| 18/11/2026 | Sources directes | openai.com/news, DeepMind, sifted.eu non balayés ; Tier B/C non balayés ; PitchBook sans exploitation ; résultats NVIDIA T3 FY2027 non retrouvés ; Remanence non confirmé ; Isomorphic : conclu ou en discussion à vérifier ; valo IPO Anthropic contradictoire. | Non résolu — Dernier check OpenAI laissé au 12/10 |
19/11/2026 | SOURCES | openai.com/news : HTTP 403 au web_fetch ; OpenAI couvert via newsletters | non résolu
23/11/2026 | SOURCES | openai.com, DeepMind, Commission, sifted.eu, tiers B/C non balayés ; PitchBook corps illisible ; IPO Anthropic chiffres 1 source | non résolu
24/11/2026 | SOURCES | openai.com, DeepMind, Commission, sifted.eu, tiers B/C non balayés ; PitchBook corps non exploité ; Huang retour non confirmé | non résolu
25/11/2026 | SOURCES | openai.com, DeepMind index, presscorner Commission (contenu non rendu), sifted.eu, tiers B/C non balayés ; PitchBook corps illisible ; page z.ai/blog/glm-5.4 non exploitable ; sphère publique sans fait daté | non résolu
26/11/2026 | SOURCES | openai.com, DeepMind, Commission (Quantum Act texte primaire), sifted.eu, tiers B/C non balayés ; PitchBook corps illisible ; page Anthropic news entrée 26/11 sans titre | non résolu
27/11/2026 | SOURCES | openai.com, DeepMind, Commission, sifted.eu, tiers B/C non balayés ; PitchBook corps non exploité ; recherches publique sans fait daté ; ElevenLabs 33 Md$ 1 source | non résolu
30/11/2026 | SOURCES | openai.com, DeepMind, Commission, sifted.eu, tiers B/C non balayés ; PitchBook non lu ; texte BIS primaire non consulté ; date llama.cpp 1.0 et étude CLEAR non confirmées | non résolu
01/12/2026 | SOURCES | openai.com, DeepMind, Commission, sifted.eu, tiers B/C non balayés ; AlphaSignal/PitchBook non exploités ; Riverlane/Sunrise 1 source ; re:Invent 2026 non indexé | non résolu
02/12/2026 | SOURCES | openai.com, DeepMind, Commission (art. 50 non relu en primaire), sifted.eu direct, tiers B/C non balayés ; PitchBook illisible ; re:Invent keynote non indexé ; Anthropic ML-KEM/ML-DSA non trouvé en primaire ; Quandela 130 M€ 1 source | non résolu
03/12/2026 | SOURCES | openai.com, DeepMind, Commission (presscorner non lisible), sifted.eu direct, tiers B/C non balayés ; PitchBook illisible (2 envois) ; corps déclaration commune PQC Anthropic non lu ; page primaire Ergo tronquée (params/prix/licence non vérifiés) | non résolu
04/12/2026 | SOURCES | Commission presscorner, DeepMind, sifted.eu direct, tiers B/C non balayés ; PitchBook illisible (2 envois) ; Mistral Crash Dynamics corps non lu ; billets OpenAI Dots/PQC non lus ; Claude on-prem absent d'anthropic.com/news ; plan Snabe 1 source | non résolu
07/12/2026 | SOURCES | Commission presscorner non rendu, DeepMind, OpenAI, sifted.eu direct, tiers B/C non balayés ; PitchBook illisible ; economie.gouv.fr 403 (bilan Notre IA non lu) ; AlphaSignal 06/12 non exploité ; billets Mistral/Qwen4/MiniMax primaires non lus | non résolu
08/12/2026 | SOURCES | Commission presscorner, OpenAI, DeepMind, sifted.eu direct, tiers B/C non balayés ; PitchBook illisible ; AlphaSignal 07-08/12 non exploités ; Aikido date et Viktor investisseurs non confirmés ; Gemini 4 Neon date lancement non vérifiée ; Mellanox 1 source | non résolu
09/12/2026 | SOURCES | Commission presscorner, OpenAI, DeepMind, sifted.eu direct, tiers B/C non balayés ; PitchBook illisible ; TLDR/TLDR AI 08/12 aperçus seuls ; billets primaires Microsoft/Anthropic non lus ; White Circle/Quobly 1 source | non résolu
11/12/2026 | SOURCES | Commission presscorner, OpenAI, DeepMind, sifted.eu direct, tiers B/C non balayés ; PitchBook/TLDR Data non exploités ; billet Anthropic risk report 10/12 non lu ; Mimic/BFL rumeur ; PDF Commission manipulation non lu | non résolu
14/12/2026 | SOURCES | Commission presscorner, OpenAI, DeepMind, sifted.eu direct, tiers B/C non balayés ; PitchBook/TLDR/The Batch 11/12 non exploités ; WSJ/Axios et PDF Anthropic non lus ; Duet/Toon 1 source | non résolu
15/12/2026 | SOURCES | Commission presscorner, DeepMind, sifted.eu direct, tiers B/C non balayés ; PitchBook illisible ; PDF OpenAI/GPT-6.3 non lus (titres seuls) ; TRACE Act congress.gov non lu ; Perplexity 35 Md$ 1 source ; recherches UK/Inde/France sans fait daté | non résolu
16/12/2026 | SOURCES | openai.com, DeepMind, Commission, sifted.eu direct, tiers B/C non balayés ; PitchBook/TLDR illisibles ; billets Anthropic 15/12 non lus (404) ; Calcore/Iconic/Veeam 1 source ; date DeepSeek 1214 non confirmée | non résolu
18/12/2026 | SOURCES | Commission presscorner, sifted.eu direct, tiers B/C non balayés ; PitchBook/TLDR/TLDR Data non exploités ; page Mistral 5 et Claude Conjectures non lues ; π1 primaire non retrouvé ; Burnham plan date non confirmée ; Mistral 229 M€ 1 source | non résolu
21/12/2026 | SOURCES | Commission presscorner, sifted.eu direct, tiers B/C non balayés ; PitchBook 18-20/12 non exploités ; billet anthropic.com Safeguards 404 (lu via TechCrunch/recherche) ; page Mistral 5 non lue ; Bloomberg Nvidia non lu (relais) ; Sénat S. 6088 1 source ; BEO/Vertical dates d'annonce non précisées | non résolu
22/12/2026 | SOURCES | Commission presscorner, sifted.eu direct, tiers B/C non balayés ; PitchBook non exploité ; billets anthropic.com speed limit/constitution/alignement et openai.com Voyager/GPT-Ada non lus (titres, relais TechCrunch) ; Opus 5.6 page lue ; recherches France/Inde/Chine/Europe sans fait daté ; Nanda date contradictoire ; incident OpenAI–Hugging Face non retrouvé | non résolu
23/12/2026 | SOURCES | Commission presscorner, sifted.eu direct (403), tiers B/C non balayés ; PitchBook/TLDR 22/12 non exploités ; Mistral Discovery corps non lu ; billets OpenAI Canada/Financial Services non lus ; articles TechCrunch 22/12 titres seuls ; SAP–Pigment, Earendil, Quantum Systems 1 source | non résolu
24/12/2026 | SOURCES | Commission presscorner, tiers B/C non balayés ; PitchBook 23/12 non exploité ; METR (100 k/311 k car.) et billet OpenAI EIM-1 lus partiellement ; Palo Alto–Terra, Cloudflare titres seuls ; S. 6088 date Sénat divergente | non résolu
25/12/2026 | SOURCES | Commission presscorner, tiers B/C non balayés ; PitchBook/Sifted 24/12 aperçus seuls ; page Anthropic entrée 25/12 sans titre ; Cybercab, Axios chiffrement, Rubin AWS GA titres/relais ; S. 6088 date Sénat divergente | non résolu
28/12/2026 | SOURCES | Commission presscorner, sifted.eu (403), tiers B/C non balayés ; PitchBook 26-27/12 illisible (lien seul) ; billet OpenAI EIM-1 et corps TechCrunch 27/12 (Taïwan, Gemini crypto) non lus ; date d'entrée en vigueur S. 6088 divergente (01/01 vs 02/01) ; Velatir date non confirmée | non résolu
29/12/2026 | SOURCES | Commission presscorner, sifted.eu, tiers B/C non balayés ; PitchBook 28/12 illisible (lien seul) ; Tom's Hardware corps non récupéré ; Calcalist non relu ; date entretien Huang divergente ; anthropic.com entrée 29/12 sans titre | non résolu
30/12/2026 | SOURCES | Commission presscorner, sifted.eu, openai.com, tiers B/C non balayés ; PitchBook 29/12 non exploité (aperçus) ; billet AWS Bedrock/Learner-1/Plasmova non lus (relais) ; entrée Anthropic 30/12 sans titre ; blog NVIDIA sans billet depuis 14/12 ; date divulgation Mistral divergente (27 vs 28/12) | non résolu
31/12/2026 | SOURCES | Commission presscorner, openai.com, sifted.eu, tiers B/C non balayés ; PitchBook 30/12 non exploité ; DeepMind dates au mois seulement ; WSJ non lu ; entrée Anthropic 31/12 sans titre ; 1X NEO autonomie 1 source | non résolu
01/01/2027 | SOURCES | Commission presscorner, sifted.eu, tiers B/C non balayés ; PitchBook 31/12 non exploité ; entrée Anthropic 01/01/2027 sans titre ; fil Anthropic sécurité et NYT non lus ; Mistral/DeepMind/NVIDIA non re-fetchés (fériés) ; S. 6088 entrée en vigueur non confirmée | non résolu
