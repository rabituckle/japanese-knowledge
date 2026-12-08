# Japanese Knowledge Base & Learning Repository

A structured, machine-readable, and human-friendly knowledge base for Japanese language learning. Each lesson is stored as an independent Markdown file using **YAML Frontmatter** for structured data (easily parsed into JSON for flashcard/quiz apps) and **Markdown Body** for concise grammar caveats and rule-based notes.

---

## 1. Directory & File Naming Convention

- **File Format:** Markdown (`.md`) with YAML Frontmatter.
- **Naming Pattern:** `lesson-XX.md` (zero-padded two-digit lesson number, e.g., `lesson-01.md`, `lesson-04.md`).
- **Recommended Folder Structure:**
  ```text
  japanese-kb/
  ├── README.md
  └── lessons/
      ├── lesson-01.md
      ├── lesson-02.md
      └── lesson-04.md
  ```

---

## 2. Core Data Rules

1. **Japanese Script & Romaji Policy:** All Japanese display entries (`study`, `kanji`, `examples`) must strictly use Kana (Hiragana/Katakana) or Kanji. Romaji is strictly reserved for the dedicated `vocabulary[].reading` field (using standard Wapuro/Hepburn typing format, e.g., `ou`, `aa`) for app indexing, search, and typing drills.
2. **Lesson Title Convention:** Use the official Japanese lesson title or core phrase directly from the textbook (e.g., `"ここは どこですか"`).
3. **Progressive `study` Field:** The `study` field represents the exact written form you are required to memorize at that lesson's stage (e.g., Kana in earlier lessons, Kanji immediately when learned in the current or prior lessons).
4. **Strict Vocabulary vs. Kanji Separation (No Redundancy):**
  - Only include words from the lesson's official vocabulary list (plus personal supplemental vocabulary) inside `vocabulary`.
  - **Do NOT duplicate** words that appear exclusively as illustrative examples in the `kanji` section (`kanji[].examples`) into `vocabulary`.
5. **Append-Only Kanji Upgrade Rule:**
  - **Never overwrite** past lesson files when you learn new Kanji.
  - When a new lesson introduces Kanji characters belonging to a vocabulary word learned in an earlier lesson (e.g., `がっこう` learned in Lesson 3/4, and `校` learned in a later lesson), **append that word in its Kanji form (`学校`) to the `vocabulary` list of the new lesson**. This ensures spaced-repetition/quiz apps treat the Kanji upgrade as a new active study item without breaking historical progress.
6. **Functional Grammar Consolidation (Patterns):**
  - Consolidate textbook sentence variations into **functional grammar patterns** centered on particle usage, word roles, and interrogatives (e.g., merging affirmative and interrogative forms into a single `です(か)` pattern) rather than splitting repetitive word swaps into separate entries.
  - Store all corresponding textbook example sentences inside the `patterns[].examples` array.
7. **Rule-Based Notes (Markdown Body):**
  - Document phonetic shifts, counters, or grammar nuances using **general formulas and exception rules** rather than exhaustive enumeration lists.

---

## 3. Lesson Template (`lesson-XX.md`)

Copy and paste the template below when initializing a new lesson file.

```markdown
---
lesson: 4
title: "ここは どこですか"
updated_at: "2026-12-08"

vocabulary:
  - id: 1
    study: "ここ"
    reading: "koko"
    kanji: null
    meaning: "Chỗ này"
  - id: 2
    study: "がっこう"
    reading: "gakkou"
    kanji: "学校"
    meaning: "Trường học"
  - id: 3
    study: "入口"
    reading: "iriguchi"
    kanji: "入口"
    meaning: "Lối vào"

kanji:
  - char: "口"
    han_viet: "KHẨU"
    kun: ["くち", "ぐち"]
    on: ["コウ", "ク"]
    examples:
      - word: "口"
        reading: "くち"
        meaning: "Miệng"
      - word: "入口"
        reading: "いりぐち"
        meaning: "Lối vào"
      - word: "出口"
        reading: "でぐち"
        meaning: "Lối ra"

patterns:
  - id: 1
    title: "Định vị địa điểm & Hỏi nơi chốn (ここ / そこ / あそこ / どこ)"
    formula: "N(địa điểm / đại từ) は N(địa điểm / đại từ / どこ) です(か)。"
    meaning: "[N1] là [N2] / ở [N2] (hoặc hỏi ở đâu với どこ)."
    examples:
      - jp: "ここ は 日本 です。"
        vi: "Chỗ này là Nhật Bản."
      - jp: "ここ は どこ ですか。"
        vi: "Chỗ này là chỗ nào?"
      - jp: "きょうしつ は あそこ です。"
        vi: "Phòng học là chỗ kia."
  - id: 2
    title: "Biểu thị sở hữu & Xuất xứ (Trợ từ の + どこ)"
    formula: "N1 は N2(người / tên nước / どこ) の N3 です(か)。"
    meaning: "[N1] là [N3] của [N2] (hoặc hỏi xuất xứ của nước nào với どこ の)."
    examples:
      - jp: "私 の 国 は ベトナム です。"
        vi: "Đất nước của tôi là Việt Nam."
      - jp: "えん は 日本 の おかね です。"
        vi: "Yên là tiền của Nhật Bản."
      - jp: "これ は どこ の おかね ですか。"
        vi: "Đây là tiền của nước nào?"
---

## Lưu ý đặc biệt

### Cách đọc số hàng trăm (100 – 900)
- **Cấu trúc chung:** `[Số đếm từ 1 đến 9] + ひゃく` (riêng 100 đọc là `ひゃく`, không dùng `いちひゃく`).
- **Các trường hợp biến âm đặc biệt:**
  - **300:** `さん` + `ひゃく` $\rightarrow$ **さんびゃく** (biến âm thành *byaku*)
  - **600:** `ろく` + `ひゃく` $\rightarrow$ **ろっぴゃく** (âm ngắt + biến âm thành *pyaku*)
  - **800:** `はち` + `ひゃく` $\rightarrow$ **はっぴゃく** (âm ngắt + biến âm thành *pyaku*)
```

---

## 4. Field-by-Field Schema Reference

### Metadata
| Field | Type | Description |
| :--- | :--- | :--- |
| `lesson` | `integer` | Lesson number. |
| `title` | `string` | Official Japanese lesson title from the textbook. |
| `updated_at` | `string` | Last modified date in `YYYY-MM-DD` format. |

### `vocabulary` (Array of Objects)
| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `integer` | Sequential index within the lesson (`1, 2, 3...`). |
| `study` | `string` | Target written form for current study & testing (Kana or Kanji). |
| `reading` | `string` | Standard Romaji pronunciation/typing key (e.g., `gakkou`, `iriguchi`). |
| `kanji` | `string \| null` | Full standard Kanji form of the word (use `null` if none exists). |
| `meaning` | `string` | Vietnamese definition. |

### `kanji` (Array of Objects)
| Field | Type | Description |
| :--- | :--- | :--- |
| `char` | `string` | Single target Kanji character. |
| `han_viet` | `string` | Uppercase Sino-Vietnamese reading (Âm Hán Việt). |
| `kun` | `string[]` | Native Japanese readings (Kun'yomi) in Hiragana. |
| `on` | `string[]` | Sino-Japanese readings (On'yomi) in Katakana. |
| `examples` | `object[]` | 2–4 representative words containing this Kanji (`word`, `reading`, `meaning`). |

### `patterns` (Array of Objects)
| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `integer` | Sequential functional pattern index within the lesson. |
| `title` | `string` | Functional description of the grammar point & key particles/words (in Vietnamese). |
| `formula` | `string` | Consolidated structural template covering affirmative/interrogative variations. |
| `meaning` | `string` | Vietnamese translation template matching the formula. |
| `examples` | `object[]` | List of textbook example sentence pairs (`jp`, `vi`) demonstrating the pattern. |

### Markdown Body (Below second `---`)
- Free-form Markdown section reserved for **Lưu ý đặc biệt** (general phonetic/counting formulas, exception rules, nuance comparisons between near-synonyms, and common mistakes).

---

## 5. App Extraction & Parsing Guide

When building an application on top of this repository:
- **JavaScript / TypeScript:** Use `gray-matter` to split the YAML frontmatter (`data`) and Markdown body (`content`).
- **Python:** Use `python-frontmatter` (`post = frontmatter.load("lesson-04.md")`) to access `post["vocabulary"]`, `post["kanji"]`, `post["patterns"]`, and `post.content`.
- **Flashcard / Typing Mode:** Query `vocabulary[].study` as the prompt/answer key, `vocabulary[].reading` for Romaji typing validation or pronunciation hints, and `vocabulary[].meaning` as the Vietnamese cue.
- **Grammar Drill Mode:** Iterate through `patterns[].examples` to test sentence translation or fill-in-the-blank particle exercises.
