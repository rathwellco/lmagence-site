# lmagence-site

Site web pour **LM Agence** — opérée par Noémie Arbique.
Domaine : [lmagence.ca](https://lmagence.ca)

---

## Status

**Phase 0 — page placeholder** (neutre, en attendant le discovery + brand finale)

Le type exact d'agence n'est pas encore confirmé. La page actuelle est volontairement sobre et adaptable à n'importe quel positionnement.

---

## Stack actuelle

- **Single-file HTML** — aucun build, aucune dépendance backend
- **Google Fonts** : Cormorant Garamond + Inter (CDN)
- **Hébergement** : Cloudflare Pages (à connecter)
- **Domaine** : lmagence.ca

À terme, ce repo deviendra le site complet (probablement **Astro + Tailwind** basé sur [starter-service-site](https://github.com/rathwellco/starter-service-site)).

---

## Direction visuelle actuelle (placeholder)

| Élément | Valeur |
|---------|--------|
| Couleurs | `#f7f5f1` cream / `#1a1a1a` noir / `#d9d6cf` border |
| Typo | Cormorant Garamond (titres serif) + Inter (body) |
| Style | Sobre, élégant, neutre — agnostique au type d'agence |
| Langues | FR + EN |

Ce design est provisoire — à raffiner une fois le brand confirmé post-discovery.

---

## Déploiement Cloudflare Pages

1. Aller sur Cloudflare Pages → **Create a project** → **Connect to Git**
2. Sélectionner `rathwellco/lmagence-site`
3. Build settings :
   - Framework preset : **None**
   - Build command : *(laisser vide)*
   - Build output directory : `/`
4. Deploy
5. Custom domain : ajouter `lmagence.ca` + `www.lmagence.ca` (DNS à pointer vers Cloudflare)

Chaque push sur `main` redéploie automatiquement.

---

## Contacts brand

- **Owner** : Noémie Arbique
- **Phone** : TBD (à câbler dans `index.html` → `tel:`)
- **Email** : TBD (à câbler dans `index.html` → `mailto:`)

---

## TODO avant déploiement

1. Récupérer le téléphone de Noémie et le câbler (`href="tel:+1XXXXXXXXXX"`)
2. Récupérer le courriel et le câbler (`href="mailto:..."`)
3. Confirmer le nom "LM Agence" et le type d'agence
4. (Optionnel) Logo image si dispo

---

© LM Agence — Groupe Rathwell Inc.
