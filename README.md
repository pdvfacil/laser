# Personalização a Laser — Dashboard

Painel de controle das gravações a laser (Gamer & Cell × MiLaser), no mesmo layout do dashboard
de Conserto, mas **totalmente separado dele**: repositório, Firebase, usuários e dados próprios.

## Arquivos

- `index.html` — o painel inteiro
- `firebase-config.js` — dados do projeto Firebase do Laser
- `logo.jpeg` — logo

## Configurar o Firebase (uma vez só)

1. Em https://console.firebase.google.com crie um projeto **novo** (ex.: `laser-gamercell`).
2. **Build → Authentication → Sign-in method** → ative **E-mail/senha**.
3. **Authentication → Settings → Authorized domains** → adicione `pdvfacil.github.io`.
4. **Build → Firestore Database → Create database** → modo **produção** → `southamerica-east1`.
5. **Firestore Database → Rules** → apague tudo, cole as regras abaixo e clique em **Publish**.
6. Configurações do projeto (engrenagem) → **Seus apps** → `</>` (Web) → registre um app →
   copie os valores do `firebaseConfig` para `firebase-config.js`.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function myRole() {
      return request.auth != null &&
        exists(/databases/$(database)/documents/usuarios/$(request.auth.uid))
        ? get(/databases/$(database)/documents/usuarios/$(request.auth.uid)).data.get('role', '')
        : '';
    }
    function isAdmin()   { return myRole() == 'admin'; }
    function canWrite()  { return myRole() in ['admin', 'operador']; }
    function hasAccess() { return myRole() in ['admin', 'operador', 'leitura']; }
    function setupDone() { return exists(/databases/$(database)/documents/config/setup); }

    match /gravacoes/{id} {
      allow read: if hasAccess();
      allow write: if canWrite();
    }
    match /config/listas {
      allow read: if hasAccess();
      allow write: if isAdmin();
    }
    // Primeiro acesso: só pode ser criado uma vez, junto com o administrador.
    match /config/setup {
      allow read: if true;
      allow create: if request.auth != null && !setupDone() &&
        getAfter(/databases/$(database)/documents/usuarios/$(request.auth.uid)).data.role == 'admin';
    }
    // Dono do painel = quem fez o primeiro acesso (uid gravado em config/setup).
    // Nenhum outro administrador consegue alterar ou excluir o dono.
    function ownerUid() { return get(/databases/$(database)/documents/config/setup).data.uid; }

    match /usuarios/{uid} {
      allow read: if request.auth != null && (request.auth.uid == uid || isAdmin());
      allow create: if isAdmin();
      allow update, delete: if isAdmin() && (uid != ownerUid() || request.auth.uid == uid);
      allow create: if request.auth != null && request.auth.uid == uid && !setupDone() &&
        existsAfter(/databases/$(database)/documents/config/setup) &&
        request.resource.data.role == 'admin';
    }
  }
}
```

## Primeiro acesso

Na primeira vez que o site abre, a tela de login pede para **criar o administrador** (nome de
usuário + senha). Isso só acontece uma vez: depois disso, novos usuários são criados em
⚙️ Configurações → Usuários. Faça o primeiro acesso logo depois de publicar.

## Perfis

| role       | O que pode |
|------------|------------|
| `leitura`  | Ver e imprimir |
| `operador` | Ver, imprimir e lançar/editar/excluir gravações |
| `admin`    | Tudo: listas, comissão MiLaser, planilha e usuários |

O usuário que fez o primeiro acesso aparece como "Protegido" e não pode ser alterado nem excluído
por outros administradores — a proteção está nas regras do Firestore.

Todos entram só com **nome de usuário e senha** (internamente o Firebase usa
`nome@gamercell.local`, que nunca recebe e-mail).

## Dados (Firestore)

- `gravacoes` — uma gravação por documento: `data` (AAAA-MM-DD), `ano`, `mes`, `produto`, `tipo`, `qtd`, `valor`, `obs`
- `config/listas` — produtos, tipos de gravação, comissão MiLaser e loja parceira
- `usuarios/{uid}` — `nome`, `usuario`, `role`

## Planilha

⚙️ Configurações → Planilha: **baixar** todos os lançamentos em .xlsx ou **importar** uma
planilha no mesmo formato (abas `Lançamentos` e `Listas`). Importar substitui todos os lançamentos.
