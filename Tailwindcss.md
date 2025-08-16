# Utility Classes

- Tailwind breaks CSS into tiny reusable classes.

- Each class does one thing only.

- Instead of writing a whole CSS rule like:
```
.button {
  background-color: blue;
  color: white;
  padding: 1rem 2rem;
  border-radius: 0.5rem;
}
```

in Tailwind, you just write:

```
<button class="bg-blue-500 text-white px-8 py-4 rounded-lg">
  Click Me
</button>
```
# Tailwind CSS Class Deep Dive: `p-4`

---

## What is `p-4`?

The Tailwind class `p-4` adds **padding** to *all sides* of an element.

- `p` stands for **padding**  
- `4` is the spacing scale unit, where each unit equals `0.25rem` (4px)  
- So `p-4` = `padding: 1rem;` (16px) on all sides

---

## Why is padding important?

Padding creates **space inside** an element, pushing the content away from its edges — making your UI look clean and readable.

---

## Tailwind’s Spacing Scale

Tailwind uses a consistent spacing scale for padding, margin, gap, space, etc. Here are common padding classes and their CSS equivalent:

| Class | Padding Value       | Pixels (approx.) |
|-------|---------------------|------------------|
| p-0   | 0                   | 0px              |
| p-1   | 0.25rem             | 4px              |
| p-2   | 0.5rem              | 8px              |
| p-3   | 0.75rem             | 12px             |
| **p-4** | **1rem**            | **16px**         |
| p-5   | 1.25rem             | 20px             |
| p-6   | 1.5rem              | 24px             |
| p-8   | 2rem                | 32px             |
| p-10  | 2.5rem              | 40px             |

---

## Syntax variants for padding

Tailwind lets you control padding on specific sides:

| Class   | Applies padding to        |
|---------|--------------------------|
| `p-4`   | all sides                |
| `pt-4`  | padding-top              |// Think of p-4 as a full pie and p-1, p-2, p-3, and p-4 as quarters.
| `pr-4`  | padding-right            |
| `pb-4`  | padding-bottom           |
| `pl-4`  | padding-left             |
| `px-4`  | padding-left and padding-right  |
| `py-4`  | padding-top and padding-bottom  |

---

## Usage Example

```html
<div class="p-4 bg-gray-100 border">
  This div has 1rem padding on all sides.
</div>

```

## What is Margin?

`m-4`
The Tailwind class `m-4` adds **margin** to *all sides* of an element.

- `m` stands for **margin**  
- `4` is the spacing scale unit, where each unit equals `0.25rem` (4px)  
- So `m-4` = `margin: 1rem;` (16px) on all sides

---

## Why is margin important?

Margin creates **space outside** an element, pushing it away from other elements — helping your layout breathe and preventing clutter.

---

## Tailwind’s Spacing Scale

Tailwind uses the same consistent spacing scale for margin as for padding. Here are common margin classes and their CSS equivalent:

| Class | Margin Value       | Pixels (approx.) |
|-------|---------------------|------------------|
| m-0   | 0                   | 0px              |
| m-1   | 0.25rem             | 4px              |
| m-2   | 0.5rem              | 8px              |
| m-3   | 0.75rem             | 12px             |
| **m-4** | **1rem**            | **16px**         |
| m-5   | 1.25rem             | 20px             |
| m-6   | 1.5rem              | 24px             |
| m-8   | 2rem                | 32px             |
| m-10  | 2.5rem              | 40px             |

---

## Syntax variants for margin

Tailwind lets you control margin on specific sides:

| Class   | Applies margin to        |
|---------|--------------------------|
| `m-4`   | all sides                |
| `mt-4`  | margin-top               |
| `mr-4`  | margin-right             |
| `mb-4`  | margin-bottom            |
| `ml-4`  | margin-left              |
| `mx-4`  | margin-left and margin-right  |
| `my-4`  | margin-top and margin-bottom  |

---

## Usage Example

```html
<div class="m-4 bg-green-100 border">
  This div has 1rem margin on all sides.
</div>
```

## Borders & Border Radius

- Border width: border, border-2, border-4

- Border color: border-red-500, border-gray-300

- Rounded corners: rounded, rounded-lg, rounded-full
```
Example:

<div class="border-4 border-blue-500 rounded-lg p-4">
  Box with border and rounded corners
</div>
```
## Box Shadow

- shadow-sm, shadow, shadow-lg, shadow-xl

Example:

<div class="shadow-lg p-4 bg-white">Box with shadow</div>