Projeto em React usando firebase de um Miniblog, onde o usuário pode criar seu cadastro e postar seus momentos. Disponível no curso de React da [Udemy](https://www.udemy.com/course/react-do-zero-a-maestria-c-hooks-router-api-projetos/).

## Para rodar localmente

1. Crie seu projeto no Firebase Console:  
   [https://console.firebase.google.com](https://console.firebase.google.com)

2. Copie os arquivos de exemplo

   # No CMD (Windows):
   copy src\environments\environment.example.ts src\environments\environment.ts
   copy src\environments\environment.example.ts src\environments\environment.prod.ts

Se você usa Git Bash, PowerShell ou Linux/Mac, use este comando:

cp src/environments/environment.example.ts src/environments/environment.ts
cp src/environments/environment.example.ts src/environments/environment.prod.ts

Depois edite os arquivos src/environments/environment.ts (desenvolvimento) e environment.prod.ts (produção) com suas próprias chaves do Firebase.

npm install
npm start