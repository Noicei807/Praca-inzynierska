FROM node:22-bookworm-slim

WORKDIR /project

COPY backend/package.json backend/package-lock.json* ./backend/
COPY shared/package.json shared/package-lock.json* ./shared/

RUN cd backend && npm ci
RUN cd shared && npm ci

COPY shared ./shared
COPY backend ./backend

WORKDIR /project/backend
EXPOSE 3001

CMD ["npx", "tsx", "server.ts"]