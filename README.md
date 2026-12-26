<div align="center">

<img src="assets/icon.svg" width="88" alt="Icône de Sunny UI : un soleil dans une fenêtre" />

# Sunny UI

**Les écrans que toute application React finit par refaire : connexion, profil, en-tête, pages protégées.<br/>En TypeScript, sur Material UI.**

[![npm](https://img.shields.io/npm/v/@happykiller/sunny-ui?label=npm&color=F6B12A&style=flat-square)](https://www.npmjs.com/package/@happykiller/sunny-ui)

**Français** · [English](README.en.md)

</div>

Sunny UI fournit des composants, mais aussi des pages entières et les appels qui vont avec : ouvrir une session, enregistrer une passkey, changer un mot de passe. Les textes sont livrés en français et en anglais.

Les composants suivent votre thème Material UI : vos couleurs et votre typographie s'appliquent sans réglage particulier.

- **Pages prêtes à l'emploi** : connexion, profil, conditions d'utilisation, page introuvable.
- **Accès protégé** : la session est vérifiée avant l'affichage, avec renvoi vers la connexion si elle a expiré.
- **Passkeys** : enregistrement, connexion et suppression, sans mot de passe.
- **Mise en page** : en-tête, pied de page, gabarits public et protégé.
- **Messages éphémères** : une file de notifications commune à toute l'application.
- **Champ de saisie validé**, entièrement typé comme le reste.

Côté serveur, son pendant est [Sunny APIs](https://github.com/Happykiller/sunny-apis).

## Installation

```bash
npm install @happykiller/sunny-ui
```

Votre projet fournit aussi ces dépendances (`peerDependencies`) :

```bash
npm install react react-dom react-router-dom react-i18next @mui/material @emotion/react @emotion/styled \
  zustand framer-motion @passwordless-id/webauthn
```

React 19 est requis ; Material UI est accepté en 7, 8 ou 9.

## Exemple

```tsx
import { LayoutProtected, Footer, FlashMessage } from '@happykiller/sunny-ui';

function App() {
  return (
    <>
      <LayoutProtected
        header={<MyHeader />}
        footer={<Footer systemInfoUsecase={systemInfoUsecase} />}
        sessionInfoUsecase={sessionInfoUsecase}
        loggerService={loggerService}
        contextStore={contextStore}
      >
        {/* les pages de l'application */}
      </LayoutProtected>

      <FlashMessage />
    </>
  );
}
```

## Ce que contient la bibliothèque

| Famille | Éléments |
|---|---|
| Composants | [`Header`](docs/components/Header.md), [`Footer`](docs/components/Footer.md), [`Guard`](docs/components/Guard.md), [`Input`](docs/components/Input.md), [`FlashMessage`](docs/components/FlashMessage.md) |
| Gabarits | [`LayoutPublic`](docs/components/LayoutPublic.md), [`LayoutProtected`](docs/components/LayoutProtected.md) |
| Pages | `Login`, `Profile`, `CGU`, `NotFound` |
| État | `useFlashStore` |
| Cas d'usage | connexion, session, passkeys, mot de passe, informations système |
| Services | accès GraphQL (réel et factice), journalisation |
| Traductions | `translation.fr`, `translation.en` |

## Documentation

- [Guide d'utilisation](docs/user-guide.md)
- [Référence des composants](docs/components)
- [Guide de contribution](docs/contributor-guide.md)

## Licence

ISC.
