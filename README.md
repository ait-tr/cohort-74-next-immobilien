This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.


## Render 
- SSG - это когда для всех сгенерирован один и тот же код на серевере



// 1. создадим schema для db
// 2. сгенерировать миграцию
// 3. провести миграции - мигрировать 
// 4. server action для добавления 
// 5. серверный или клиентский компонент form, где используется серверное действие
// 6. страница где отображаются
// 7. серверное действие для удаления
// 8. добавить кнопку удаления с использованием server action


Префиксы для названий коммитов
- "fix: navlink to homepage" - испаравили что-то
- "feat: delete btn for todos" - добавление нового функционала
- "style: login page" - стилизовали страничку регистрации
- "refactor: sum function" - отрефаторили функцию
- "perf: sum function" - улучшили perfomance - сделали быстрее работала
- "build: update config" - измения для того чтобы билд проходил
- "chore: add biome" - работа по дому - настройка например eslint 