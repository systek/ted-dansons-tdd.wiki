Hurdal 28.04.23

## Kursholders notater

Start med å demonstrere slutt-produktet i branch _05_container_

## 1 Component 30 min

<table><tr>
<th>Før</th>
<th>Etter</th>
<tr>
<td><ul>
<li>Checkout _01-component_</li>
<li>README.md</li><li>Vise AsyncData</li>
<li>Fremgangsmåter i Customer.spec.tsx: mocks, setup props, render: sjekk om komponent rendres</li>
<li>react-testing-library vs enzyme</li>
</ul></td>
<td><ul>
<li>Checkout _01-component_forslag_</li>
<li>vise ulike fremgangsmåter i Customer.spec.[each].tsx</li>
<li>Se på Order.[spec].tsx</li>
<li>Demonstrer app ved å endre data i App.tsx</li>
</ul></td>
</tr>
</tr></table>

## 2 Data-fangst: selectors 20 min

- Checkout _02-selectors_forslag_
- Demonstrer impl/test

## 3 Data-fangst: reducers 20 min

<table><tr>
<th>Før</th>
<th>Etter</th>
<tr>
<td><ul>
<li>Checkout _03-reducers_</li>
<li>Kort intro om immer og immer-utils og toAction</li>
<li>demonstrer app.actions.ts - lim inn i App.tsx

```ts
import { order } from "./redux/app/app.actions";
console.log(order({ placedOder: "new Order" }));
```

</li>
</ul></td>
<td><ul>
<li>Checkout _03-reducer_forslag_</li>
<li>Demonstrer impl/test</li>

</ul></td>
</tr>
</tr></table>

## 4 Data-fangst: saga 40 min

<table><tr>
<th>Før</th>
<th>Etter</th>
<tr>
<td><ul>
<li>Checkout _03-saga_</li>
<li>Demonstrer  asyncOk/asyncError </li>
<li>vise mock api </li>
<li> vise første saga-test </li>
</ul></td>
<td><ul>
<li>Checkout _03-saga_forslag_</li>
<li>gå gjennom ulike scenario</li>
</ul></td>
</tr>
</tr></table>

## 5 Connection / containers

- Checkout _05-container_forslag_
- Vise endring i api + storage
- Vise at vi provider store via index.tsx => redux/store / redux/saga +++
