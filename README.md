# Japanese Knowledge Base & Learning Repository

A structured, machine-readable, and human-friendly knowledge base for Japanese language learning. Each lesson is stored as an independent Markdown file using **YAML Frontmatter** for structured data (easily parsed into JSON for flashcard/quiz apps) and **Markdown Body** for free-form grammar notes and semantic comparisons.

---

## 1. Directory & File Naming Convention

* **File Format:** Markdown (`.md`) with YAML Frontmatter.
* **Naming Pattern:** `lesson-XX.md` (zero-padded two-digit lesson number, e.g., `lesson-01.md`, `lesson-05.md`).
* **Recommended Folder Structure:**
  ```text
  japanese-kb/
  ├── README.md
  └── lessons/
      ├── lesson-01.md
      ├── lesson-02.md
      └── lesson-05.md
  ```

---

## 2. Core Data Rules

1. **No Romaji Policy:** All Japanese entries must strictly use Kana (Hiragana/Katakana) or Kanji.
2. **Progressive `study` Field:** The `study` field represents the exact written form you are currently required to memorize at that lesson's stage (e.g., Kana in earlier lessons, Kanji in later lessons).
3. **Append-Only Kanji Upgrade Rule:**
   * **Never overwrite** past lesson files when you learn new Kanji.
   * When a new lesson introduces Kanji characters belonging to a vocabulary word learned in an earlier lesson (e.g., `がっこう` learned in Lesson 3, and `校` learned in Lesson 6), **append that word in its Kanji form (`学校`) to the `vocabulary` list of the current lesson** (`lesson-06.md`). This ensures spaced-repetition/quiz apps treat the Kanji upgrade as a new active study item without breaking historical progress.

---

## 3. Lesson Template (`lesson-XX.md`)

Copy and paste the template below when initializing a new lesson file.

```markdown
---
lesson: 5
title: "Vị trí & Sự tồn tại (あります / います)"
updated_at: "2026-12-08"

vocabulary:
  - id: 1
    study: "あります"
    kanji: "有ります"
    meaning: "Có, ở (đồ vật)"
  - id: 2
    study: "上"
    kanji: "上"
    meaning: "Bên trên"
  - id: 3
    study: "かぎ"
    kanji: "鍵"
    meaning: "Chìa khóa"

kanji:
  - char: "中"
    han_viet: "TRUNG"
    kun: ["なか"]
    on: ["チュウ"]
    examples:
      - word: "中"
        reading: "なか"
        meaning: "Bên trong"
      - word: "中国"
        reading: "ちゅうごく"
        meaning: "Trung Quốc"

patterns:
  - id: 1
    title: "Chỉ vị trí của đồ vật"
    formula: "N(vật) は N(địa điểm) の N(vị trí) に あります。"
    meaning: "[Vật] ở [vị trí] của [địa điểm]."
    example_jp: "でんわ は つくえ の 上 に あります。"
    example_vi: "Điện thoại ở trên bàn."
---

## Lưu ý đặc biệt

### Phân biệt となり / そば / 近く
* **となり (隣):** Sát vách, liền kề ngay bên cạnh; dùng cho 2 đối tượng cùng loại (người - người, nhà - nhà).
* **そば (側):** Ngay gần bên trong tầm với; dùng cho mọi đối tượng kể cả khác loại (bàn - cửa sổ), có thể dùng nghĩa bóng.
* **近く (近く):** Khu vực lân cận, vùng xung quanh; phạm vi rộng hơn そば.
```

---

## 4. Field-by-Field Schema Reference

### Metadata
| Field | Type | Description |
| :--- | :--- | :--- |
| `lesson` | `integer` | Lesson number. |
| `title` | `string` | Lesson topic or core grammar summary (in Vietnamese). |
| `updated_at` | `string` | Last modified date in `YYYY-MM-DD` format. |

### `vocabulary` (Array of Objects)
| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `integer` | Sequential index within the lesson (`1, 2, 3...`). |
| `study` | `string` | Target written form for current study & testing (Kana or Kanji). |
| `kanji` | `string \| null` | Full standard Kanji form of the word (use `null` or `"-"` if none exists). |
| `meaning` | `string` | Vietnamese definition. |

### `kanji` (Array of Objects)
| Field | Type | Description |
| :--- | :--- | :--- |
| `char` | `string` | Single target Kanji character. |
| `han_viet` | `string` | Uppercase Sino-Vietnamese reading (Âm Hán Việt). |
| `kun` | `string[]` | Standalone / native Japanese readings (Kun'yomi) in Hiragana. |
| `on` | `string[]` | Compound / Sino-Japanese readings (On'yomi) in Katakana. |
| `examples` | `object[]` | 3–4 representative words containing this Kanji (`word`, `reading`, `meaning`). |

### `patterns` (Array of Objects)
| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `integer` | Sequential pattern index within the lesson. |
| `title` | `string` | Short functional description of the grammar point (in Vietnamese). |
| `formula` | `string` | Structural template using standard notation (`N`, `V`, particles). |
| `meaning` | `string` | Vietnamese translation template matching the formula. |
| `example_jp` | `string` | Reference Japanese sentence. |
| `example_vi` | `string` | Vietnamese translation of the example sentence. |

### Markdown Body (Below second `---`)
* Free-form Markdown section reserved for **Lưu ý đặc biệt** (special grammar caveats, nuance comparisons between near-synonyms, common mistakes, and textbook reading notes).

---

## 5. App Extraction & Parsing Guide

When building an application on top of this repository:
* **JavaScript / TypeScript:** Use `gray-matter` to split the YAML frontmatter (`data`) and Markdown body (`content`).
* **Python:** Use `python-frontmatter` (`post = frontmatter.load("lesson-05.md")`) to access `post["vocabulary"]`, `post["kanji"]`, `post["patterns"]`, and `post.content`.
* **Flashcard / Typing Mode:** Query `vocabulary[].study` as the prompt/answer key and `vocabulary[].meaning` as the Vietnamese cue.
