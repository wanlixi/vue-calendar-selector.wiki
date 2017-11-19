在calendar-selector.vue中添加了一个filters，
```
<template>
  <p>{{controlsMonth | filterMonth}}</p>
</emplate>
export default {
  filters: {
    filterMonth (month) {
      return month = month < 10 ? `0${month}` : month
    }
  }
}
```