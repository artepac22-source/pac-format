# PAC Format — Technical Specification

## Version 1.0
Status: Frozen  
Author: Pablo Andrés Coloma  
Origin: Argentina  
Date: 2026-01-14

---

## Purpose

The PAC format defines a structured container designed to store and transport one or more PAC units, preserving human experience rather than optimizing technical data.

The format does not interpret, optimize, or modify content.  
It exists solely to preserve fidelity to the original human experience.

---

## File Characteristics

- File extension: `.pac`
- Type: Structured container
- Encoding: UTF-8
- Base representation: JSON
- Human-readable: Yes
- Machine-readable: Yes

---

## Root Structure

A valid `.pac` file MUST contain the following root fields:

```json
{
  "pac_version": "1.0",
  "container_id": "string",
  "created_at": "ISO-8601",
  "units": []
}
