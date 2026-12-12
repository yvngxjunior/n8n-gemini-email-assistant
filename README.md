# Assistant IA de réponse aux e-mails (n8n + Gemini)

Projet personnel : workflow n8n connecté à Gemini qui simule un assistant générant des réponses à des e-mails. Aucune boîte mail réelle n'est lue : les e-mails sont simulés.

## Fonctionnement

- Deux déclencheurs : test manuel (3 e-mails de test) ou webhook `POST /webhook/simulate-email`.
- Normalisation des champs (expéditeur, objet, corps, ton souhaité).
- Chaîne LLM Gemini avec consignes système (contexte entreprise, règles d'escalade) et sortie JSON structurée (catégorie, urgence, langue, confiance, objet et corps de la réponse, résumé du raisonnement).
- Correction automatique du JSON invalide via un second modèle Gemini.
- Routage : escalade vers un brouillon à valider par un humain si `needs_human_review` est vrai, si l'urgence est `high` ou si la confiance est inférieure à 0.75. Sinon, réponse automatique simulée.
- Gestion des erreurs : réponse 502 pour les appels webhook, journalisation en mode manuel.

## Importer et tester

1. Dans n8n : Menu (...) > Import from File > `workflow.json`.
2. Associer une credential Google Gemini (clé Google AI Studio) aux nœuds *Gemini Draft Model* et *Gemini JSON Fixer*.
3. Cliquer sur *Execute workflow* : les 3 e-mails de `samples/test_emails.json` sont traités.
4. Test webhook (URL de test affichée dans le nœud webhook) :

```bash
curl -X POST "<URL_DE_TEST_WEBHOOK>" -H "Content-Type: application/json" -d '{"sender_name":"Lucas Moreau","sender_email":"l.moreau@studio-kinetik.io","subject":"Horaires du support","body":"Bonjour, quels sont vos horaires de support en semaine ?","tone_preference":"courtois et direct"}'
```

## Résultats observés

- SIM-001 (facture) : réponse automatique simulée.
- SIM-002 (remise de 25 %) : escalade vers validation humaine, aucune remise promise.
- SIM-003 (erreur 500 + remboursement) : escalade, brouillon prudent sans engagement ferme.

## Pistes d'évolution

Remplacer les déclencheurs de simulation par un Gmail Trigger ou IMAP, et les nœuds finaux par la création de brouillon ou l'envoi d'e-mail avec notification.

Stack : n8n, Gemini (Google AI Studio), JSON Schema, prompt engineering.
