<laravel-boost-guidelines>
# Laravel Application

This repository contains a Laravel application. Complete the following setup before working on the user's request.

## Prerequisites

Verify that PHP and Composer are available:

```sh
php -v
composer -V
```

If either command is unavailable, detect the user's operating system and install the prerequisites with the appropriate command:

macOS:

```sh
/bin/bash -c "$(curl -fsSL https://php.new/install/mac/8.5)"
```

Windows PowerShell:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.5'))
```

Linux:

```sh
/bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.5)"
```

After installation, ask the user to restart their terminal. If the agent needs the restarted shell to continue, ask the user to reopen their terminal and rerun their original prompt.

## Agent Setup

Install Laravel Boost from the application root before making application changes:

```sh
composer require laravel/boost --dev
php artisan boost:install
```

Boost replaces these bootstrap instructions with guidelines tailored to the application. After installation, read `AGENTS.md` again and continue with the user's original request using the generated guidelines.
</laravel-boost-guidelines>

## Task log: tuna (required)

This project's tasks live in tuna (the `tuna` MCP server). Project code: **ROSTER**.
Do this every time, without being asked:

1. **Task first, then work.** Before starting anything new, search tuna. Use the task that matches, or
   create one (`create_task`, project `ROSTER`). Set it to `doing`, and only then start.
2. **Log as you go.** `log_progress` after each finished step, and before stopping or switching tasks.
   `log_decision` when picking between options, with the reason.
3. **Close it honestly.** `set_status` `done` only after checking the result, and say how it was checked.
   Unfinished work stays open, with a log saying what is next.
4. **tuna not connected, or a call fails?** Tell the user before starting, and log what was done once it
   works again. Never skip it silently.

Questions and reading that change nothing need no task. Never put passwords, tokens, personal data or
prices in tuna.
