# Backend TypeScript And Nest Syntax

## TypeScript Imports

Backend imports often include decorators and types:

```ts
import { Controller, Post, UseGuards, Body, Delete, Param, Put } from '@nestjs/common';
import { JwtAuthGuard } from '../session/guards/jwt-auth.guard';
import { CreateFolderDto, UpdateFolderDto } from '@modules/folders/dto';
import { User } from '@modules/app/decorators/user.decorator';
// server/src/modules/folders/controller.ts:1-4
```

Syntax notes:

- These are named imports.
- `@nestjs/common` provides framework decorators.
- `@modules/...` is a TypeScript path alias, not an npm package.
- DTOs are classes used as typed/validated request bodies.

## Class Decorators

```ts
@InitModule(MODULES.FOLDER)
@Controller('folders')
export class FoldersController implements IFoldersController {
  constructor(protected foldersService: FoldersService) {}
} // server/src/modules/folders/controller.ts:13-16
```

Syntax notes:

- `@Controller('folders')` tells Nest this class handles `/folders` routes.
- `@InitModule(MODULES.FOLDER)` is a custom ToolJet decorator used for module/feature metadata.
- `implements IFoldersController` says this class should satisfy an interface.
- `constructor(protected foldersService: FoldersService)` is TypeScript shorthand: it declares and assigns a protected property.

Expanded mentally:

```ts
export class FoldersController {
  protected foldersService: FoldersService;

  constructor(foldersService: FoldersService) {
    this.foldersService = foldersService;
  }
}
```

## Method And Parameter Decorators

```ts
@InitFeature(FEATURE_KEY.CREATE_FOLDER)
@UseGuards(JwtAuthGuard, FeatureAbilityGuard)
@Post()
async create(@User() user, @Body() createFolderDto: CreateFolderDto) {
  return await this.foldersService.createFolder(user, createFolderDto);
} // server/src/modules/folders/controller.ts:18-23
```

Syntax notes:

- `@InitFeature(...)` marks the feature for ToolJet’s feature/ability system.
- `@UseGuards(...)` runs guards before the method.
- `@Post()` binds this method to HTTP POST `/folders`.
- `@User()` is a custom parameter decorator that extracts the current user.
- `@Body()` extracts the request body and uses `CreateFolderDto` as its type.
- `async` lets the method `await` promises.

## Guards

```ts
@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
// server/src/modules/session/guards/jwt-auth.guard.ts:1-5
```

Syntax notes:

- `@Injectable()` lets Nest create/inject this class.
- `extends AuthGuard('jwt')` inherits Passport JWT behavior.
- Empty class body means this guard uses the base behavior without overriding it.

## DTO Decorator Syntax

`CreateFolderDto`:

```ts
export class CreateFolderDto {
  @IsString()
  @IsNotEmpty({ message: "Folder name can't be empty" })
  @Transform(({ value }) => {
    const newValue = sanitizeInput(value);
    return newValue.trim();
  })
  @Validate(AllowedCharactersValidator)
  @MaxLength(50, { message: 'Maximum length has been reached.' })
  name: string;

  @IsString()
  type: string;
} // server/src/modules/folders/dto/index.ts:30-43
```

Syntax notes:

- Decorators stack. All decorators above `name` apply to `name`.
- `name: string` is a TypeScript property declaration.
- `@Transform(({ value }) => ...)` destructures `value` from an object argument.
- `sanitizeInput(value)` is called before `.trim()`.
- The global `ValidationPipe` makes DTO decorators active for incoming requests (`server/src/main.ts:167-172`).

Custom validator:

```ts
@ValidatorConstraint({ name: 'AllowedCharactersValidator', async: false })
class AllowedCharactersValidator implements ValidatorConstraintInterface {
  private errorMsg: string;

  validate(value: string) {
    if (value.match(/^[a-zA-Z0-9 -]+$/) === null) {
      this.errorMsg = 'Special characters are not accepted.';
      return false;
    }
    return true;
  }
} // server/src/modules/folders/dto/index.ts:13-28
```

Syntax notes:

- `private errorMsg: string` means only this class can access the field.
- `value: string` declares a parameter type.
- Regex `/^[a-zA-Z0-9 -]+$/` allows letters, numbers, spaces, and hyphens.
- Returning `false` fails validation.

## Service Class Syntax

```ts
@Injectable()
export class FoldersService implements IFoldersService {
  async createFolder(user, createFolderDto: CreateFolderDto) {
    const folderName = createFolderDto.name;
    const type = createFolderDto.type;
    return await dbTransactionWrap(async (manager: EntityManager) => {
      const folder = await catchDbException(async () => {
        return await manager.save(
          manager.create(Folder, {
            name: folderName,
            createdAt: new Date(),
            updatedAt: new Date(),
            organizationId: user?.organizationId,
            type,
          })
        );
      }, [
        {
          dbConstraint: DataBaseConstraints.FOLDER_NAME_UNIQUE,
          message: 'This folder name is already taken.',
        },
      ]);

      return decamelizeKeys(folder);
    });
  }
} // server/src/modules/folders/service.ts:11-35
```

Syntax notes:

- `@Injectable()` means Nest can inject this service into controllers.
- `async createFolder(...)` returns a promise.
- `createFolderDto: CreateFolderDto` is a typed parameter.
- `dbTransactionWrap(async (manager: EntityManager) => { ... })` passes an async callback into a transaction helper.
- `user?.organizationId` is optional chaining.
- Object shorthand `type` means `type: type`.
- `new Date()` creates timestamps.
- The array passed to `catchDbException` maps database constraint names to friendly messages.

## App Creation Service Syntax

```ts
async create(user: User, appCreateDto: AppCreateDto) {
  const { name, icon, type, prompt } = appCreateDto;
  return await dbTransactionWrap(async (manager: EntityManager) => {
    const app = await this.appsUtilService.create(name, user, type as APP_TYPES, !!prompt, manager);
    const appUpdateDto = new AppUpdateDto();
    appUpdateDto.name = name;
    appUpdateDto.slug = app.id;
    appUpdateDto.icon = icon;
    await this.appsUtilService.update(app, appUpdateDto, user.organizationId, manager);
    return decamelizeKeys(app);
  });
} // server/src/modules/apps/service.ts:66-93
```

Syntax notes:

- `const { name, icon, type, prompt } = appCreateDto` is object destructuring.
- `type as APP_TYPES` is a TypeScript type assertion.
- `!!prompt` converts a value to a boolean.
- `new AppUpdateDto()` constructs a class instance.
- `this.appsUtilService.update(...)` calls another injected dependency.

## Bootstrapping Syntax

```ts
async function bootstrap() {
  const app = await NestFactory.create<NestExpressApplication>(
    await AppModule.register({ IS_GET_CONTEXT: false }),
    { bufferLogs: true, abortOnError: false }
  );

  app.setGlobalPrefix(urlPrefix + 'api', { exclude: pathsToExclude });
  app.enableVersioning({ type: VersioningType.URI, defaultVersion: VERSION_NEUTRAL });
  await app.listen(port, listen_addr);
} // server/src/main.ts:37-143
```

Syntax notes:

- `NestFactory.create<NestExpressApplication>` uses a generic type argument.
- `await AppModule.register(...)` means module creation is async.
- Object literal `{ bufferLogs: true, abortOnError: false }` configures Nest boot.
- `await app.listen(...)` waits for the server to start.

