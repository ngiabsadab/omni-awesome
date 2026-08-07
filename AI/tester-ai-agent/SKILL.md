---
name: dart-add-unit-test
description: Write and organize unit tests for functions, methods, and classes using `package:test`. Use when creating new logic or fixing bugs to ensure code remains correct and regression-free.
metadata:
  model: models/gemini-3.1-pro-preview
  last_modified: Fri, 07 Aug 2026
---

# Testing Dart and Flutter Applications

## Contents

- Structuring Test Files
- Writing Tests
- Choosing the Right Test Double
- Executing Tests
- Test Implementation Workflow
- Examples

---

# Structuring Test Files

Organize test files to mirror the `lib` directory structure.

- Place all test code inside the `test/` directory.
- Append `_test.dart` to every test file.
- Place integration tests under `integration_test/`.

Example

```
lib/
  src/
    user_service.dart

test/
  src/
    user_service_test.dart
```

---

# Writing Tests

Use `package:test` for Dart applications and `package:flutter_test` for Flutter applications.

Recommended practices:

- Group related tests with `group()`.
- Create independent test cases with `test()`.
- Verify outcomes using `expect()`.
- Use `async` / `await` for asynchronous tests.
- Initialize shared resources inside `setUp()`.
- Release resources inside `tearDown()`.
- Prefer readable Arrange-Act-Assert structure.

Example

```dart
group('Calculator', () {
  late Calculator calculator;

  setUp(() {
    calculator = Calculator();
  });

  test('adds two numbers', () {
    expect(calculator.add(2, 3), 5);
  });
});
```

---

# Choosing the Right Test Double

Select the Test Double based on the behavior you need to test rather than using Mock for every dependency.
If a dependency both returns data and produces side effects, split verification: use a Stub or Fake for the data-returning behavior and verify only the side-effect-producing methods with a Mock.

| Type | Purpose | Verify Interaction |
|-------|----------|--------------------|
| Stub | Return predefined data | ❌ |
| Fake | Lightweight working implementation | ❌ |
| Mock | Verify outgoing interactions | ✅ |

## Stub

Use a Stub when the dependency only provides data for the system under test.

Characteristics

- Returns predefined values.
- Does not verify invocation count.
- Best choice for testing business logic.

Example naming

```
UserRepositoryStub
ProductApiStub
```

---

## Fake

Use a Fake when a lightweight implementation makes the test easier to understand.

Characteristics

- Contains simplified working logic.
- Usually stores data in memory.
- Suitable for repositories, caches, or databases.

Example naming

```
FakeInMemoryDatabase
FakeCacheRepository
```

---

## Mock

Use a Mock only when verifying interactions with external systems.

Characteristics

- Verifies whether methods were called.
- Verifies call count.
- Verifies parameters.

Typical examples

- Email service
- Analytics
- Kafka producer
- Event publisher
- Database writer

Example naming

```
EmailServiceMock
PaymentGatewayMock
```

---

## Best Practices

### Prefer Stub for Business Logic

If the dependency only returns data required for calculation, use a Stub.

✔ Good

```
PricingService
    ↓
ProductRepositoryStub
```

✘ Avoid

```
PricingService
    ↓
MockProductRepository
```

---

### Reserve Mock for Side Effects

Use Mocks only to verify outgoing commands.

Examples

- Sending email
- Publishing events
- Writing to database
- Calling external APIs

---

### Keep Production Code Clean

Production code must never depend on testing concepts.

Avoid

```
if (isMock) {
   ...
}
```

Use Dependency Injection instead.

---

### Mockito Usage

`package:mockito` is a framework for creating Test Doubles.

Using Mockito does **not** automatically mean the object is acting as a Mock.

Use Mockito with `verify()` only when the test needs to confirm that a method was called on a dependency responsible for a side effect, such as sending an email or writing to a database.

---

# Executing Tests

Pure Dart

```
dart test
```

Flutter

```
flutter test
```

Integration Test

```
flutter test integration_test
```

---

# Test Implementation Workflow

Task Progress

- [ ] Create the test file.
- [ ] Import the required libraries.
- [ ] Create `main()`.
- [ ] Configure shared setup.
- [ ] Select the appropriate Test Double.
- [ ] Group related tests.
- [ ] Write assertions.
- [ ] Execute tests.
- [ ] Review failures.
- [ ] When a test fails, first determine whether the failure indicates a bug in the implementation or an incorrect assertion in the test, and document which was the case before fixing it.
- [ ] Fix implementation or assertions.
- [ ] Re-run until passing.

---

# Examples

## Example 1 - Business Logic Using a Stub

```dart
class UserRepositoryStub implements UserRepository {
  @override
  Future<User> loadUser() async {
    return User(id: '1', name: 'Alice');
  }
}

void main() {
  group('UserService', () {
    late UserService service;

    setUp(() {
      service = UserService(UserRepositoryStub());
    });

    test('returns user name', () async {
      final result = await service.loadName();

      expect(result, 'Alice');
    });
  });
}
```

---

## Example 2 - Verifying Side Effects Using a Mock

```dart
@GenerateNiceMocks([
  MockSpec<EmailService>(),
])

import 'notification_service_test.mocks.dart';

void main() {
  group('NotificationService', () {
    late MockEmailService emailService;
    late NotificationService service;

    setUp(() {
      emailService = MockEmailService();
      service = NotificationService(emailService);
    });

    test('sends welcome email', () async {
      await service.sendWelcomeEmail();

      verify(emailService.send(any)).called(1);
    });
  });
}
```
