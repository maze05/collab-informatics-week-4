# Week 4: XML vs JSON comparison

Team members: Hnin Akari , Theint Thinzar Win

Open `patients.xml` (Week 3 format) and `patients.json` (this week) side by side. Both files describe the same two fictional patients. Replace each `___` with your answer, then commit with the message `Complete XML vs JSON comparison`.

## 1. Identifiers and status

How does each format store a patient's `id` and `status`?

- XML: Stored as the opening <patient> tag, id="P-101" and status="critical"
- JSON: Stored inside each patient object, "id": "P-101" and "status": "critical"

## 2. Lists

How does each format store Amina Noor's list of allergies?

- XML: The allergies list is not included in patients.xml file.
- JSON: Stored as an array inside the "allergies" property ["penicillin", "latex"].

## 3. Size

Copy the numbers from the **XML vs JSON size** panel on your live site.

- patients.xml: 912 characters
- patients.json: 928 characters
- patients.json minified: 575 characters

Why is the indented JSON file larger than the minified version, and which one would a web API usually send?

The indented JSON file is larger because it contains extra spaces, indentation, and line breaks to make it easier to read. A web API usually sends minified JSON because it is smaller and requires less data to transfer.

## 4. Special characters

In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string?

JSON does not require escaping for an ampersand (&), so we can write "Sepsis & dehydration" directly. However, quotation marks ("), backslashes (\), and control characters such as newlines and tabs must be escaped inside JSON strings.

## 5. Each student explains one nested value

Write the full path from the top of `patients.json` to one nested value, and the value it returns. Example: `clinic.patients[0].contact.phone` returns `"555-0142"`. Each student picks a different value.

| Student | Path | Value |
| --- | --- | --- |
| Hnin Akari | clinic.patients[0].contact.phone | "555-0142" |
| Theint Thinzar Win| clinic.patients[1].contact.preferredLanguage | "English" |

## 6. Which format would you choose?

In one or two sentences: when would your team pick JSON, and when would you still pick XML?

Our team would choose JSON for web and mobile applications because it is lightweight, easy to read, and works well with APIs. We would still choose XML when working with systems that require structured document formats or existing XML-based data.
