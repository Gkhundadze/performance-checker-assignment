# დავალება – Performance Checker

## მიზანი

შექმენით JavaScript პროგრამა, რომელიც გაზომავს სინქრონული და ასინქრონული ფუნქციების შესრულების დროს.

## დავალების აღწერა

შექმენით **Performance Checker**, რომელიც მიიღებს ფუნქციას, გაუშვებს მას და გაზომავს მისი შესრულების დროს.

პროგრამამ უნდა იმუშაოს როგორც ჩვეულებრივ (`sync`), ასევე ასინქრონულ (`async`) ფუნქციებთან.

## მოთხოვნები

- შექმენით `performanceChecker()` ფუნქცია.
- პირველ პარამეტრად მიიღოს Callback Function.
- შეძლოს დამატებითი არგუმენტების მიღება (`...args`).
- გამოიყენოს `performance.now()`.
- თუ გადაცემული ფუნქცია ასინქრონულია, დაელოდოს მის დასრულებას (`await`).
- დააბრუნოს:
  - ფუნქციის შედეგი;
  - დაწყების დრო;
  - დასრულების დრო;
  - შესრულების სრული დრო.

## მაგალითი (Sync)

```js
function sum(limit) {
    let total = 0;
    for (let i = 0; i < limit; i++) {
        total += i;
    }
    return total;
}

performanceChecker(sum, 10000000);
```

## მაგალითი (Async)

```js
async function fetchData() {
    await new Promise(resolve => setTimeout(resolve, 1000));
    return "Done!";
}

await performanceChecker(fetchData);
```

## Bonus

### Level 1
- 100-ჯერ გაუშვით ერთი და იგივე ფუნქცია.
- გამოთვალეთ საშუალო შესრულების დრო.

### Level 2
იპოვეთ:
- ყველაზე სწრაფი შესრულება;
- ყველაზე ნელი შესრულება.

### Level 3
დააბრუნეთ ინფორმაცია ობიექტის სახით:

```js
{
  result,
  startTime,
  endTime,
  executionTime
}
```

### Level 4
შექმენით `PerformanceChecker` კლასი შემდეგი მეთოდებით:

- `measure()`
- `measureMultiple()`
- `getAverageTime()`
- `getFastestExecution()`
- `getSlowestExecution()`

## შეფასების კრიტერიუმები

- სწორი ლოგიკა
- `performance.now()`-ის გამოყენება
- Callback Function
- Async/Await მხარდაჭერა
- სუფთა და წაკითხვადი კოდი
- თანამედროვე JavaScript (ES6+)