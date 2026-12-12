# Planner 2027

Planner pessoal (PWA) para tablet, telemóvel e PC: Hoje, Semana, Foco e logística, Tarefas, Despejo mental (com caneta), Reset e Saúde (ciclo, mente, corpo, análise por trimestre, semestre e ano).

- Sem build: `index.html` + `sw.js` + `manifest.webmanifest`, publicado no GitHub Pages.
- Funciona sem internet depois de aberto uma vez (service worker).
- Sincronização opcional com Firebase (Auth Google + Firestore), igual ao Planner Docente. Os dados são cifrados no aparelho (AES-GCM 256, chave derivada da palavra-passe de sincronização com PBKDF2) antes de sair: o Firestore só guarda texto ilegível.

## Ligar a sincronização (uma vez)

1. Usa o mesmo projeto Firebase do Planner Docente. Os documentos ficam em `utilizadores/{uid}/planner/p27-*`, ao lado dos do Planner Docente, sem se misturarem.
2. As regras do Firestore têm de permitir que cada pessoa só leia e escreva os seus documentos:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /utilizadores/{uid}/planner/{doc} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

3. Em Authentication → Settings → Authorized domains tem de estar `patriciarrais.github.io` (já lá está se o Planner Docente sincroniza).
4. Na app: ⚙ Definições → cola o `firebaseConfig` → Entrar com Google → cria a palavra-passe de sincronização no primeiro aparelho; nos outros, escreve a mesma.

## Segurança

- **Dados no aparelho cifrados:** ao abrir, a app pede uma palavra-passe (mín. 10 caracteres). Os dados ficam em `localStorage` só cifrados (AES-GCM 256, chave PBKDF2-SHA256 com 600 000 iterações e sal aleatório). A chave só existe em memória enquanto a app está aberta.
- **Bloqueio automático:** sem uso durante 10 min e ao voltar à app depois de 5 min fora (ajustável em ⚙ Definições). Há o botão 🔒 no topo. 5 tentativas erradas geram uma espera que vai crescendo.
- **Palavra-passe esquecida:** não há forma de a recuperar. As saídas são repor uma cópia cifrada ou apagar os dados do aparelho e voltar a entrar na sincronização.
- **Cópias de segurança:** são sempre cifradas com a palavra-passe em uso no momento.
- **Política de segurança (CSP):** a app só carrega código de si própria, das fontes Google e do Firebase, e só comunica com o Firebase.
- **Repositório público:** o código não tem dados nem chaves. O `firebaseConfig` fica só no aparelho, e não é secreto. O que protege a conta são as regras do Firestore.

### Recomendações na consola (uma vez)

1. Confirma as regras do Firestore acima. Se não houver mais nada no projeto, acrescenta no fim `match /{document=**} { allow read, write: if false; }`.
2. Google Cloud Console → APIs e serviços → Credenciais → a chave «Browser key» → restringir a referenciadores HTTP: `patriciarrais.github.io/*`.
3. Authentication → Settings → Authorized domains: deixar só `patriciarrais.github.io` e `localhost`.
4. Ativar a verificação em 2 passos na conta Google.
