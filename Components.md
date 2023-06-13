# Component Documentation

## Before Continue

You can see the structure of this project code [here](https://github.com/elcoputra/github-repositories-explorer/wiki/Structure)

this project is using atomic design, you can read [here](https://atomicdesign.bradfrost.com/chapter-2/)

## Atoms

Atom is smalest component, contain just 1 element

### Button

`Button.tsx` is jsx component react

`Button.css.tsx` is syling

`Button.test.tsx` unit test suite

- accepted props

```ts
id: string; // this is required, id is used for recoil key too
text?: string; // your button text
type?: "button" | "submit" | "reset";
action?: () => void; // the empty callback trigger on click
```

> `id` , id props if for determine of key on state recoil, used for disable state by key id name

### Input

`Input.css.ts` is jsx component react

`Input.test.tsx` is syling

`Input.test.tsx` unit test suite

#### Props

input have exported type, `PropsInput`

```ts
export type PropsInput = {
  type: // aceppted type
    | "text"
    | "email"
    | "password"
    | "number"
    | "tel"
    | "search"
    | "url"
    | "date"
    | "time"
    | "datetime-local"
    | "month"
    | "week"
    | "color"
    | "file"
    | "range"
    | "hidden";
  required?: boolean; // true if input is required
  autoFocus?: boolean; // true when need to auto focus when rendered
  placeholder?: string; // placeholder of input
  autoComplete?: boolean; // set false if dont want have native auto complete
  id: string; // required, need for key name on recoil state
  disabled?: boolean; // give true if want to disabled
};
```

### Separator

`Separator.tsx` basic verticalline separator

### Container

responsive container predefined

`Container.tsx` is jsx component react

`Container.css.ts` is syling

`Container.test.tsx` unit test suite

#### Props Type

```ts
export type PropsContainer = {
  padding?: string;
  margin?: string;
  center?: boolean;
};
```

---

## Molecules

molecules is the midle size component, this have one name like search box, this component have 3 element, form, label, and the input

### 

---

## Organism

organism is like want to create header, contaon all part for 1 section

---

## Layouts

layout is layout

###

---

## Pages

page is page
