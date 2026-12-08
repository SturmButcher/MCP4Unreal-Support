# Pomoc MCP4Unreal

To oficjalne publiczne repozytorium pomocy dla MCP4Unreal.

**Języki:** [English](README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [简体中文](README.zh-Hans.md)

Obsługiwane: MCP4Unreal 1.0.1 dla Unreal Engine 5.8 w systemie Windows x64, tylko edytor. Inne wersje silnika, inne platformy i spakowane gry nie są obsługiwane.

## Dokumentacja

To repozytorium nie zawiera przewodników. Dokumentacja jest dołączona do wtyczki, w jego folderze `Docs`: `Engine\Plugins\Marketplace\<MCP4Unreal>\Docs` (Fab) / `<Project>\Plugins\MCP4Unreal\Docs`.

- `INSTALLATION.md`: wymagania, instalacja i włączenie wtyczki, punkt końcowy edytora, most STDIO, weryfikacja konfiguracji, aktualizacja i odinstalowanie.
- `QUICK_START.md`: pierwsze wywołania: kontrola stanu, wyświetlanie listy narzędzi i aktorów, podgląd zmiany oraz uruchomienie przykładowego przepływu pracy.
- `CLIENT_SETUP.md`: łączenie klienta MCP przez Streamable HTTP lub STDIO, token uwierzytelniania, szablony klientów, weryfikacja i typowe błędy połączenia.
- `COMPATIBILITY.md`: obsługiwany silnik i platforma, objęte transporty i klienci oraz uwagi o modułach opcjonalnych.
- `LIMITATIONS.md`: czego wersja 1.0.1 nie obejmuje oraz zakres każdego obszaru narzędzi.
- `SECURITY.md`: przewodnik bezpieczeństwa wtyczki: token uwierzytelniania, domyślne ograniczenie do loopback, limity żądań, wykonywanie kodu Python, bramki potwierdzeń i prywatność raportów pomocy.
- `TROUBLESHOOTING.md`: typowe objawy wraz z przyczynami i rozwiązaniami oraz sposób eksportu pakietu pomocy.
- `EXAMPLES.md`: omówione przykłady wykorzystujące narzędzia dostarczane z wtyczką.

## Przed utworzeniem zgłoszenia

1. Sprawdź wersje MCP4Unreal i Unreal Engine.
2. Przeszukaj istniejące zgłoszenia i ogranicz kroki odtworzenia problemu do minimum.
3. Użyj formularza [zgłoszenia błędu](../../issues/new?template=bug_report.yml&language=Polski) lub [prośby o funkcję](../../issues/new?template=feature_request.yml&language=Polski).
4. Możesz pisać po polsku; tłumaczenie na angielski nie jest wymagane.

W Unreal Editor akcja **Otwórz zgłoszenie w GitHub** (w Preferencjach edytora w sekcji MCP4Unreal, w szybkich akcjach stanu MCP oraz w oknie wyświetlanym po awarii) po potwierdzeniu otwiera w przeglądarce formularz zgłoszenia błędu. Wstępnie wypełnia język, wersję MCP4Unreal, wersję Unreal Engine, wersję Windows i podsumowanie. Sprawdź te pola i uzupełnij resztę. Nic nie jest wysyłane automatycznie.

## Wymagane informacje

- Wersja MCP4Unreal oraz wersja lub kompilacja Unreal Engine.
- Wersja Windows, używany klient MCP i tryb połączenia (Streamable HTTP lub STDIO).
- Dokładna nazwa narzędzia, jeśli ją znasz.
- Jasne kroki odtworzenia problemu oraz oczekiwany i rzeczywisty rezultat.
- Informacja, czy nieudane wywołanie zgłosiło `possibly_applied`.
- Kod i komunikat błędu z odpowiedzi narzędzia oraz parametry wysłanego żądania (najpierw usuń tokeny, prywatne ścieżki i prywatne nazwy).
- Czy odpowiedź zawierała `truncated` lub odmowę.
- Tylko jeśli jest potrzebny, krótki, zanonimizowany fragment dziennika.
- Opcjonalnie: zanonimizowany lokalny pakiet pomocy. W swoim kliencie MCP uruchom `diagnostics.preview_support_bundle` i przejrzyj wynik, a następnie uruchom `diagnostics.export_support_bundle {"confirm_mutation": true}`. Plik zip zostanie zapisany w `Saved/MCP4Unreal/SupportBundles` w Twoim projekcie. Jeśli dołączasz przejrzany pakiet, podaj jego `bundle_id`.

## Ochrona danych

Nie publikuj tokenów, prywatnych promptów, danych nieopublikowanych projektów, poświadczeń, prywatnych punktów końcowych, ścieżek bezwzględnych, minidumpów ani nieprzejrzanych pakietów pomocy. MCP4Unreal nie może automatycznie tworzyć zgłoszeń ani przesyłać pakietów. Przejrzyj wstępnie wypełniony tekst i załączniki przed wysłaniem.

Luki bezpieczeństwa zgłaszaj według [SECURITY.md](SECURITY.md), a nie publicznie.
