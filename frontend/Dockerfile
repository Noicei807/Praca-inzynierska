FROM node:22-alpine AS build
WORKDIR /project

COPY frontend/package.json frontend/package-lock.json* ./frontend/
RUN cd frontend && npm ci

COPY frontend ./frontend
COPY shared ./shared

RUN cd frontend && npm run build

FROM node:22-alpine
WORKDIR /app
COPY --from=build /project/frontend/.output ./.output

ENV NODE_ENV=production
ENV HOST=0.0.0.0
ENV PORT=3000
EXPOSE 3000

CMD ["node", ".output/server/index.mjs"]