---
name: laravel-tdd
description: Desarrollo guiado por pruebas para Laravel con PHPUnit y Pest, factories, pruebas de base de datos, fakes y objetivos de cobertura.
origin: ECC
---

# Flujo de Trabajo TDD en Laravel

> Crédito: skill original de **ECC**. Se conserva y mejora su enfoque de TDD para Laravel.

Desarrolla cambios en Laravel con el ciclo rojo, verde y refactorizar. Mantén una cobertura combinada de pruebas unitarias y feature de al menos 80%, salvo que la configuración del proyecto establezca otro umbral.

## Cuándo usar

- Nuevas funcionalidades, endpoints o comandos Artisan.
- Correcciones de bugs y refactorizaciones.
- Modelos Eloquent, policies, jobs, eventos, mails y notifications.
- Integraciones HTTP y persistencia en base de datos.
- Pruebas Inertia.

Usa Pest para pruebas nuevas si ya está instalado. Sigue PHPUnit si el repositorio usa ese estilo de forma consistente o una herramienta del proyecto lo exige. No mezcles estilos en el mismo archivo.

## Flujo obligatorio

1. Identifica el comportamiento observable y los casos límite.
2. Escribe una prueba que falle por la razón correcta.
3. Ejecuta solo esa prueba para confirmar el fallo.
4. Implementa el cambio mínimo para hacerla pasar.
5. Refactoriza sin cambiar el comportamiento.
6. Ejecuta la prueba afectada y después la suite relevante.
7. Añade pruebas de autorización, validación y efectos secundarios cuando apliquen.

Evita probar detalles internos de implementación si puedes probar el comportamiento público. Una prueba debe ser independiente, determinista y dejar el entorno como lo encontró.

## Elegir la capa de prueba

| Capa | Úsala para | Evita usarla para |
|---|---|---|
| Unit | Objetos de valor, reglas de negocio puras y servicios sin framework | Rutas, middleware, Eloquent real o contenedores Laravel |
| Feature | HTTP, autenticación, validación, policies, respuestas e Inertia | Simular cada colaboración interna sin necesidad |
| Integration | Base de datos, colas, filesystem o integración entre componentes | APIs externas reales |

No llames servicios externos reales desde pruebas. Usa fakes.

## Estrategia de base de datos

Usa `RefreshDatabase` como opción predeterminada cuando la prueba toca la base de datos.

- `RefreshDatabase`: migra la base de pruebas cuando es necesario y usa transacciones cuando la conexión las soporta. Con SQLite en memoria o conexiones sin transacciones, puede ejecutar migraciones por prueba.
- `DatabaseTransactions`: úsalo solo cuando el esquema de pruebas ya existe y un rollback por prueba es suficiente.
- `DatabaseMigrations`: úsalo cuando necesites ejecutar migraciones completas antes y después de cada prueba y aceptes el coste.

Nunca apuntes las pruebas a una base de datos de desarrollo o producción. Configura un entorno `testing` separado.

```xml
<!-- phpunit.xml -->
<env name="DB_CONNECTION" value="sqlite"/>
<env name="DB_DATABASE" value=":memory:"/>
```

## Ejemplo de uso: crear un endpoint con TDD

Objetivo: un usuario autenticado puede crear un proyecto; un invitado no.

1. Escribe primero la prueba feature:

```php
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

final class StoreProjectTest extends TestCase
{
    use RefreshDatabase;

    public function test_authenticated_user_can_create_a_project(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)->postJson('/api/projects', [
            'name' => 'New Project',
        ]);

        $response
            ->assertCreated()
            ->assertJsonPath('data.name', 'New Project');

        $this->assertDatabaseHas('projects', [
            'name' => 'New Project',
            'user_id' => $user->id,
        ]);
    }

    public function test_guest_cannot_create_a_project(): void
    {
        $this->postJson('/api/projects', [
            'name' => 'New Project',
        ])->assertUnauthorized();
    }
}
```

2. Ejecuta únicamente el archivo:

```bash
php artisan test --filter=StoreProjectTest
```

3. Implementa ruta, validación y controlador hasta que ambas pruebas pasen.
4. Añade casos de validación, por ejemplo nombre ausente, demasiado largo o duplicado si la regla existe.

## Ejemplo equivalente con Pest

```php
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;

use function Pest\Laravel\actingAs;
use function Pest\Laravel\assertDatabaseHas;

uses(RefreshDatabase::class);

test('authenticated user can create a project', function () {
    $user = User::factory()->create();

    $response = actingAs($user)->postJson('/api/projects', [
        'name' => 'New Project',
    ]);

    $response
        ->assertCreated()
        ->assertJsonPath('data.name', 'New Project');

    assertDatabaseHas('projects', [
        'name' => 'New Project',
        'user_id' => $user->id,
    ]);
});

test('guest cannot create a project', function () {
    $this->postJson('/api/projects', [
        'name' => 'New Project',
    ])->assertUnauthorized();
});
```

## Factories y datos de prueba

Usa factories en lugar de insertar datos manualmente. Define estados reutilizables para escenarios significativos, como usuarios administradores, recursos archivados o suscripciones de prueba.

```php
$user = User::factory()->state(['role' => 'admin'])->create();
```

Prefiere datos explícitos para los campos relevantes a la prueba. No dependas de valores aleatorios si la aserción necesita conocerlos.

## Persistencia y Eloquent

Comprueba el resultado observable y la persistencia. Prefiere `assertDatabaseHas` y `assertDatabaseMissing` a consultas manuales cuando la intención sea verificar la base de datos.

```php
$this->assertDatabaseHas('projects', [
    'slug' => 'alpha',
]);

$this->assertDatabaseMissing('projects', [
    'slug' => 'deleted-project',
]);
```

## Fakes para efectos secundarios

Declara el fake antes de ejecutar la acción que produce el efecto. Luego comprueba qué se despachó, a quién se envió y con qué datos.

```php
use Illuminate\Support\Facades\Queue;

Queue::fake();

dispatch(new SendOrderConfirmation($order->id));

Queue::assertPushed(
    SendOrderConfirmation::class,
    fn (SendOrderConfirmation $job) => $job->orderId === $order->id,
);
```

```php
use Illuminate\Support\Facades\Notification;

Notification::fake();

$user->notify(new InvoiceReady($invoice));

Notification::assertSentTo(
    $user,
    InvoiceReady::class,
    fn (InvoiceReady $notification) => $notification->invoice->is($invoice),
);
```

Fakes habituales:

- `Bus::fake()` para jobs despachados mediante bus.
- `Queue::fake()` para trabajos en cola.
- `Event::fake()` para eventos.
- `Mail::fake()` para correos.
- `Notification::fake()` para notificaciones.
- `Http::fake()` para clientes HTTP.
- `Storage::fake()` para archivos.

No uses `Event::fake()` de forma global si necesitas que ciertos listeners reales actualicen el estado que estás comprobando. En ese caso, limita los eventos falsificados o prueba ese flujo por separado.

## HTTP y servicios externos

Aísla APIs externas con `Http::fake()` y verifica método, URL y payload.

```php
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;

Http::fake([
    'api.example.test/*' => Http::response(['id' => 'remote-123'], 201),
]);

$service->createRemoteProject($project);

Http::assertSent(fn (Request $request) =>
    $request->method() === 'POST'
    && $request->url() === 'https://api.example.test/projects'
    && $request['name'] === $project->name
);
```

Incluye pruebas para respuestas no exitosas, timeouts o payloads inválidos cuando el código los maneje.

## Autenticación y autorización

Para rutas protegidas, prueba como mínimo:

- Invitado bloqueado.
- Usuario autorizado permitido.
- Usuario autenticado sin permiso bloqueado.

Con Sanctum:

```php
use Laravel\Sanctum\Sanctum;

Sanctum::actingAs($user);

$this->getJson('/api/projects')->assertOk();
```

Para policies, prueba el comportamiento a través de HTTP cuando sea posible. Prueba `Gate` directamente solo si la policy contiene lógica compleja que merece aislamiento.

```php
use Illuminate\Support\Facades\Gate;

$this->assertTrue(Gate::forUser($owner)->allows('update', $project));
$this->assertFalse(Gate::forUser($otherUser)->allows('update', $project));
```

## Inertia

Verifica el componente y las props con `assertInertia`, no con aserciones JSON genéricas.

```php
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Inertia\Testing\AssertableInertia;
use Tests\TestCase;

final class DashboardInertiaTest extends TestCase
{
    use RefreshDatabase;

    public function test_dashboard_returns_expected_inertia_page(): void
    {
        $user = User::factory()->create();

        $this->actingAs($user)
            ->get('/dashboard')
            ->assertOk()
            ->assertInertia(fn (AssertableInertia $page) => $page
                ->component('Dashboard')
                ->where('user.id', $user->id)
                ->has('projects')
            );
    }
}
```

## Cobertura y comandos

Ejecuta primero lo más específico y termina con la suite relevante:

```bash
php artisan test --filter=StoreProjectTest
php artisan test
vendor/bin/pest
vendor/bin/phpunit
```

Para cobertura, usa el controlador disponible en el proyecto, por ejemplo `pcov` o Xdebug:

```bash
XDEBUG_MODE=coverage php artisan test --coverage
```

La cobertura es una señal, no un sustituto de pruebas útiles. Prioriza reglas de negocio, rutas críticas, errores esperados, permisos y efectos secundarios.