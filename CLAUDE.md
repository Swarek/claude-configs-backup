# Projet PeerLab - Instructions Claude

## ⚠️ ENVIRONNEMENT PRODUCTION
**ATTENTION** : Clés Stripe et Supabase en PRODUCTION. Toujours demander confirmation avant modifications critiques.

## 📊 État du projet
MVP fonctionnel avec :
- Base de données Supabase déployée (5 tables : `users`, `customers`, `agents`, `usage_logs`, `subscriptions`)
- Webhook ElevenLabs ✅ : Récupère numéros et transcriptions
- Webhook Stripe ✅ : Gère les abonnements et paiements
- Agent Mohom configuré (ID: `agent_8501k1wzd2jaevb861xcry0h35ra`)
- Système de facturation par minutes (69€/180min, 189€/540min, 329€/1000min)

## 📚 Documentation
- État complet : `/docs/implementation_complete.md`
- ElevenLabs : `/docs/elevenlabs/WEBHOOK_COMPLETE.md`
- Structure payload : `/docs/elevenlabs/PAYLOAD_STRUCTURE.md`
- Stripe : `/supabase/functions/stripe-webhook/` (webhook existant)
- Prochaine étape : `/docs/stripe/` (à documenter)

## 🔑 Points critiques
- Webhook ElevenLabs : Récupère le numéro via `external_number`, identifie l'agent via `agent_id`
- Backup fonctionnel : `/backup/elevenlabs-webhook-backup.ts`
- Test automatique : `./scripts/test-webhook.sh`
- Durée calculée depuis `time_in_call_secs` du transcript

## 📝 Règles importantes
- Toujours demander confirmation avant actions en production
- Ne créer des fichiers que si absolument nécessaire
- Préférer éditer plutôt que créer
- Documentation uniquement si demandée explicitement
- Ne jamais modifier les fichier backup, pour mettre a jour il faut en cree un nouveau avec les changements.