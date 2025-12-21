# OpenRouter Integration Test Plan

## Test Datum: 2025-12-21
## Versie: 1.0

---

## Doel
Valideren dat de OpenRouter integratie correct werkt in alle componenten van de Autonomous Researcher applicatie.

---

## Test Scope

### In Scope
- ✅ Backend OpenRouter integratie (agent.py, orchestrator.py)
- ✅ API server credential handling
- ✅ Frontend model selectie en credential management
- ✅ CLI argument parsing
- ✅ Environment variable handling
- ✅ End-to-end flow met test-mode

### Out of Scope
- ❌ Actual API calls naar OpenRouter (vereist API key)
- ❌ GPU sandbox execution (vereist Modal credentials)
- ❌ Frontend UI rendering tests (vereist browser)

---

## Test Cases

### Backend Tests

#### TC-001: Import Verificatie
**Doel**: Verifiëren dat OpenAI package correct geïmporteerd kan worden
**Verwacht**: Geen import errors
**Status**: PENDING

#### TC-002: Model Argument Parsing
**Doel**: Verifiëren dat OpenRouter model namen geaccepteerd worden
**Verwacht**: Alle 4 OpenRouter modellen geaccepteerd
**Status**: PENDING

#### TC-003: Environment Variable Handling
**Doel**: Verifiëren dat OPENROUTER_API_KEY correct gelezen wordt
**Verwacht**: Key aanwezig in environment
**Status**: PENDING

#### TC-004: Client Initialization
**Doel**: Verifiëren dat OpenAI client correct geïnitialiseerd wordt
**Verwacht**: Client object aangemaakt met correcte base_url
**Status**: PENDING

#### TC-005: Agent Routing Logic
**Doel**: Verifiëren dat agent.py correct naar OpenRouter functie routes
**Verwacht**: _run_openrouter_experiment_loop wordt aangeroepen
**Status**: PENDING

#### TC-006: Orchestrator Routing Logic
**Doel**: Verifiëren dat orchestrator.py correct naar OpenRouter functie routes
**Verwacht**: _run_openrouter_orchestrator_loop wordt aangeroepen
**Status**: PENDING

### API Server Tests

#### TC-007: Credential Model Update
**Doel**: Verifiëren dat UserCredentials openrouter_api_key field heeft
**Verwacht**: Field aanwezig in Pydantic model
**Status**: PENDING

#### TC-008: Credential Status Check
**Doel**: Verifiëren dat has_openrouter_api_key field werkt
**Verwacht**: Status correct gereflecteerd
**Status**: PENDING

### Frontend Tests

#### TC-009: TypeScript Compilation
**Doel**: Verifiëren dat frontend TypeScript compileert zonder errors
**Verwacht**: Geen compile errors
**Status**: PENDING

#### TC-010: API Types Update
**Doel**: Verifiëren dat frontend API types openrouter_api_key bevatten
**Verwacht**: Type definitions correct
**Status**: PENDING

### Integration Tests

#### TC-011: CLI Test Mode - Single Agent
**Doel**: End-to-end test van single agent met OpenRouter model
**Command**: `python main.py "test" --mode single --model openrouter/deepseek/deepseek-chat --test-mode`
**Verwacht**: Test mode succesvol, mock data getoond
**Status**: PENDING

#### TC-012: CLI Test Mode - Orchestrator
**Doel**: End-to-end test van orchestrator met OpenRouter model
**Command**: `python main.py "test" --mode orchestrator --model openrouter/deepseek/deepseek-chat --test-mode`
**Verwacht**: Test mode succesvol, mock orchestrator flow
**Status**: PENDING

---

## Test Execution Log

Test uitvoering start: [TIMESTAMP]

---

## Issues Gevonden

[To be filled during testing]

---

## Test Summary

Total Tests: 12
Passed: [TBD]
Failed: [TBD]
Skipped: [TBD]

---

## Sign-off

Tester: Claude AI Assistant
Date: 2025-12-21
Status: IN PROGRESS
