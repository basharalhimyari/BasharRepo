     LOG [NestApplication] Nest application successfully started +209ms
api-1  | [Nest] 40  - 03/11/2026, 9:44:40 PM   ERROR [ExceptionsHandler] PrismaClientKnownRequestError:
api-1  | Invalid `this.prisma.user.findUnique()` invocation in
api-1  | /usr/src/app/src/auth/services/auth.services.ts:23:53
api-1  |
api-1  |   20 async register(userDto: UserRegisterDto) {
api-1  |   21     const { email, password, name, role } = userDto;
api-1  |   22
api-1  | → 23     const existingUser = await this.prisma.user.findUnique(
api-1  |
api-1  |     at zr.handleRequestError (/usr/src/app/node_modules/@prisma/client/src/runtime/RequestHandler.ts:237:13)
api-1  |     at zr.handleAndLogRequestError (/usr/src/app/node_modules/@prisma/client/src/runtime/RequestHandler.ts:183:12)
api-1  |     at zr.request (/usr/src/app/node_modules/@prisma/client/src/runtime/RequestHandler.ts:152:12)
api-1  |     at process.processTicksAndRejections (node:internal/process/task_queues:95:5)
api-1  |     at async a (/usr/src/app/node_modules/@prisma/client/src/runtime/getPrismaClient.ts:808:24)
api-1  |     at async AuthService.register (/usr/src/app/src/auth/services/auth.services.ts:23:30)
api-1  |     at async AuthController.register (/usr/src/app/src/auth/controllers/auth.controller.ts:22:16)
api-1  |     at async /usr/src/app/node_modules/@nestjs/core/router/router-execution-context.js:46:28
api-1  |     at async /usr/src/app/node_modules/@nestjs/core/router/router-proxy.js:9:17 {
api-1  |   code: 'ECONNREFUSED',
api-1  |   meta: {
api-1  |     modelName: 'User'
api-1  |   },
api-1  |   clientVersion: '7.4.2'
api-1  | }


v View in Docker Desktop   o View Config   w Enable
