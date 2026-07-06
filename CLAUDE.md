# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current State

This repository is a newly initialized scaffold. As of the last update to this file, it contains only `README.md` (a single title line) and no source code, dependency manifests, build tooling, or tests. There are no build, lint, or test commands to run yet.

## Context

The repository is named after LangChain Academy, LangChain's course on building agents with LangGraph. The upstream course material (github.com/langchain-ai/langchain-academy) is organized as numbered `module-N/` directories containing Jupyter notebooks plus a `studio/` subdirectory with LangGraph Studio graphs, using a Python virtual environment and a `.env` file for API keys (`OPENAI_API_KEY`, `LANGCHAIN_API_KEY`, etc.). If this repository is populated with that material or coursework based on it, expect that layout — but verify against the actual contents first.

## Maintenance

Once real code lands here (notebooks, a `requirements.txt`/`pyproject.toml`, LangGraph configs, etc.), rewrite this file to document the actual setup, commands, and architecture instead of this placeholder.
