---
name: image-naming-rules
description: Standardized naming rules for academic portfolio items, including exam papers, certificates, and awards. Use this skill when renaming files for the Sunny Student Portfolio project to ensure consistency and readability.
---

# Image Naming Rules

## Overview
This skill provides a standardized naming convention for academic and personal achievement documents. It ensures that files are easily searchable and well-organized.

## Naming Guidelines

### 1. Exam Papers (考卷)
Format: `YYYYMMDD_Subject_GradeOrSemester_Topic_Page.[ext]`

- **YYYYMMDD**: Date of the exam.
- **Subject**: School subject (e.g., 數學, 英文).
- **GradeOrSemester**: Grade level or semester (e.g., 11402, 高一).
- **Topic**: Exam topic or unit.
- **Page**: Page number.

**Example:** `20260312_數學_11402_代數_P1.pdf`

### 2. Certificates and Awards (證書/獎狀)
Format: `YYYYMMDD_Subject_ContentDescription.[ext]`

- **YYYYMMDD**: Date of achievement.
- **Subject**: Category (e.g., 美術, 體育, 語言).
- **ContentDescription**: Descriptive title.
- **Constraint**: **DO NOT** include the student's name.

**Example:** `20250920_體育_虎科大鐵人家庭完成紀念.pdf`

### 3. Uncertain Content
If the content type is unclear:
1. List the potential naming options based on the metadata found.
2. Ask the user to choose the most appropriate name.

## Workflow
1. **Identify**: Determine if the file is an exam paper or a certificate.
2. **Extract**: Identify Date, Subject, and relevant details.
3. **Propose**: Generate the name based on the rules.
4. **Confirm**: Ask for user approval before applying.
