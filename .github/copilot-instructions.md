# Copilot Instructions for This Repository

## Project Overview
- This is a C#/.NET 8 console application for managing tasks.
- Simple single-project structure, no layered architecture.
- Uses System.Text.Json for serialization.

## Coding Standards
- Use async/await for I/O-bound operations.
- Use PascalCase for classes and methods, camelCase for variables.
- Keep methods short and focused.
- Use expression-bodied members for simple one-liners.

## Patterns
- Use ILogger<T> pattern for logging (even if just Console.WriteLine for now).
- Prefer LINQ over manual loops.
- Use records for DTOs and value objects.
