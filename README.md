# JavaScript DOM Practice

Two small browser apps written in plain JavaScript (no frameworks) to practise DOM manipulation, events and input validation.

| Task | Folder | What it does |
|---|---|---|
| **Expense Calculator** | [`task1-expense`](task1-expense) | Adds amounts to a list and shows the running total. Empty or non-numeric input is rejected with an alert. |
| **Book List** | [`task2-booklist`](task2-booklist) | Adds a book and its author as a new table row, each with a *Delete* button. Both fields are required. |

## Concepts practised

- Selecting elements and updating the page (`getElementById`, `innerText`, `createElement`, `appendChild`)
- Click event listeners
- **Event delegation:** a single listener on the table body handles every *Delete* button, including rows added later
- Array methods: the total is calculated with `reduce()`
- Validating input before using it

## How to run

No installation is needed. Open `index.html` from either folder in a web browser.

## Next step

The Book List builds each row with `innerHTML`, so a book title that contains HTML is rendered as HTML. Creating the cells with `textContent` would make it safe against this kind of HTML injection.

## Author

**Sadia Islam Nova** · [Portfolio](https://1804091sadia.github.io)
