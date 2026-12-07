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
