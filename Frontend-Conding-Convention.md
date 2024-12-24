### Base Rules

[eslint-config-next](https://www.npmjs.com/package/eslint-plugin-react)
[eslint-plugin-react](https://github.com/jsx-eslint/eslint-plugin-react)

### Additional Rules

#### Constants

* UPPER_CASE를 사용합니다.
* 하위 Depth에서는 camelCase를 선언합니다.

```ts
const PUBLIC_TRANSPORT_TYPE = {
  bus: 'BUS',
  taxi: 'TAXI',
  subway: 'SUBWAY',
}
```

* 목록일경우에는 suffix로 `_LIST`를 붙입니다.
```ts
const EVENT = [] (x)
const EVENT_LIST = []; (o)
```

#### Naming

* 가능하다면 약어를 사용하지 않습니다.
  * ex) And -> Android
* 약어, 두문자어, 고유명사 상관없이 통일하여 사용합니다.
  * ex) isIPv6, isIOS, isHTML -> isIpv6, isIos, isHtml
* boolean은 prefix `is-`, `has-` 등을 붙입니다. (권장)



#### Exports

* next에서 pages만 `default export` 를 허용합니다.
* 특별한 이유가 없어도 props를 export 합니다.

#### Directory Naming

#### File Naming

#### import 순서

1. bare import
2. react
3. 외부 모듈 (npm)
4. 절대경로
5. 상대경로
6. 동일 path

```ts
import 'react'
import { ReactElement } from 'react'
import styled from 'styled-component'

import { Button, Checkbox } from 'components'

import { CostTab, ReportTab } from '../tabs'

import { Calendar, CalendarProps } from './types'
```

* import가 길어질 경우 줄을 내려줍니다.
* 각 번호 (1,2,3,4,5,6) 사이에는 한줄 띄워줍니다.


#### Event

* on + domain + func 형태로 prop event 정의합니다.
* handle + domain + func 형태로 handle event 정의합니다.

```tsx
export interface ButtonProps {
  onClick: VoidFunction
}

export function Button({ onClick }): ReactElement {
  function handleClick(): void {
    onClick()
  }

  return (
    <button type="button" onClick={handleClick}>Click Me!</button>
  )
}
```