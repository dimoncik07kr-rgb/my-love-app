МЫ ❤️ — версия с Firebase Auth и Cloud Firestore.

1) Загрузите содержимое этой папки в корень GitHub-репозитория, заменив старые index.html, manifest.webmanifest и sw.js.
2) В Firebase Console включите Authentication -> Sign-in method -> Email/Password.
3) В Authentication -> Users создайте два аккаунта (или зарегистрируйтесь из приложения на двух телефонах). Запишите оба UID.
4) НЕ открывайте Firestore для всех пользователей. Пока UID обоих участников не внесены в правила, чтение/запись должны оставаться закрытыми.
5) После получения двух UID установите в Firestore Rules:
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /messages/{messageId} {
      allow read, create: if request.auth != null
        && request.auth.uid in ['UID_ПЕРВОГО', 'UID_ВТОРОГО']
        && (request.resource == null || request.resource.data.uid == request.auth.uid);
      allow update, delete: if false;
    }
  }
}
Замените UID_ПЕРВОГО и UID_ВТОРОГО настоящими UID из Firebase Authentication.
Если редактор правил выдаёт ошибку, не публикуйте небезопасные правила — попросите помощи.
Важно: Firebase apiKey в веб-конфигурации не является паролем, но безопасность обеспечивают Authentication и Rules.
