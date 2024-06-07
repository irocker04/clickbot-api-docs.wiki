# Структура JSON

Принимает на вход JSON-верстку и строит UI, основанный на нативной платформе ClickBot

## Container

Все элементы реализуют интерфейс контейнера 

```
{
  "container": {
    "containerId": Int,
    "action": Action?,
    "viewType": Int //ViewType enum,
    "viewParams": ContainerParams,
    "children": [Container],
    "contentTyp": String?,
    "source": String?,
    "bindings": Bindigns?
  }
}
```

### Параметры
| Параметры | Тип | Обязательное | Описание |
| ----------- | ----------- | ----------- | ----------- |
| containerId | Int | Да | Описание |
| action | Action | Нет | Описание |
| viewType | Int | Да | Описание |
| viewParams | ContainerParams | Да | Описание |
| children | Container[] | Да | Описание |
| contentTyp | String| Нет | Описание |
| source | String | Нет | Описание |
| bindings | Bindigns | Нет | Описание |


### ViewType enum

| Тип | Значени | Описание |
| ----------- | ----------- | ----------- |
|  image | 0 | Описание |
|  button | 1 | Описание |
|  label | 2 | Описание |
|  textField | 3 | Описание |
|  textView | 4 | Описание |
|  stack | 5 | Описание |
|  scrollView | 6 | Описание |
|  view | 7 | Описание |
|  tableView | 8 | Описание |
|  tableViewCell | 9 | Описание |
|  tableViewFooter | 10 | Описание |
|  tableViewHeader | 11 | Описание |
|  collectionView | 12 | Описание |
|  collectionViewCell | 13 | Описание |
|  collectionViewFooter | 14 | Описание |
|  collectionViewHeader | 15 | Описание |
|  centeredButton | 16 | Описание |
|  downPicker | 17 | Описание |
|  visualEffectView | 18 | Описание |
|  badge | 19 | Описание |
|  checkBox | 20 | Описание |
|  switchBox | 21 | Описание |

## Action

Action служит для реализации логики

```
{
  "nextUrl": String,
  "type": ActionType?,
}
```

### Параметры

| Параметры | Тип | Обязательное | Описание |
| ----------- | ----------- | ----------- | ----------- |
| nextUrl | String | Да | Описание |
| type | ActionType | Нет | Описание |

### ActionType Enum

| Тип | Значени | Описание |
| ----------- | ----------- | ----------- |
|  _push | url( String) | Описание |
| _present | url( String) | Описание |
| slideFromLeft | url( String) | Описание |
| slideFromRight | url( String) | Описание |
| request | url( String) | Описание |
| _pop | url( String) | Описание |
| _dismiss | url( String) | Описание |
| debug | null | Описание |
| camera | url( String) | Описание |
| contact | url( String) | Описание |
| dropPayment | null | Описание |
| dropPaymentRequest | null | Описание |
| switch | url( String) | Описание |
| saveToPref | null | Описание |
| makePayment | null) | Описание |

## ContainerParams

```
{
  "backgroundColors": [String]?,
  "borderColor": String?,
  "shadowColor": String?,
  "borderRadius": CGFloat?,
  "borderWidth": CGFloat?,
  "title": String?,
  "textColor": String?,
  "icon": String?,
  "fontSize": CGFloat?,
  "fontWeight": Int?,
  "alignment": Int?,
  "axis": Int?,
  "coordinates": ContainerCoordinates,
  "rowWidth": CGFloat?,
  "rowHeight": CGFloat?,
  "minimumLineSpacing": CGFloat?,
  "minimumInteritemSpacing": CGFloat?,
  "numberOfItemsPerLine": Int?,
  "numberOfLines": Int?,
  "keyboardType": Int?,
  "bounces": Bool?,
  "contentInset": ContainerCoordinates?,
  "showsVerticalScrollIndicator": Bool?,
  "showsHorizontalScrollIndicator": Bool?,
  "paginationEnabled": Bool?,
  "changeColor": Bool?,
  "cvCellRatio": CGFloat?,
  "scrollEnabled": Bool?,
  "blurColorTintAlpha": CGFloat?,
  "blurRadius": CGFloat?,
  "contentMode": Int?,
  "selectedIcon": String?,
  "selectedTextColor": String?,
  "isSelected": Bool?,
}
```

### Параметры

| Параметры | Тип | Обязательное | Описание |
| ----------- | ----------- | ----------- | ----------- |
|  backgroundColors |  [String] | Нет | Описание |
|  borderColor |  String | Нет | Описание |
|  shadowColor |  String | Нет | Описание |
|  borderRadius |  CGFloat | Нет | Описание |
|  borderWidth |  CGFloat | Нет | Описание |
|  title |  String | Нет | Описание |
|  textColor |  String | Нет | Описание |
|  icon |  String | Нет | Описание |
|  fontSize |  CGFloat | Нет | Описание |
|  fontWeight |  Int | Нет | Описание |
|  alignment |  Int | Нет | Описание |
|  axis |  Int | Нет | Описание |
|  coordinates |  ContainerCoordinates | Да | Описание |
|  rowWidth |  CGFloat | Нет | Описание |
|  rowHeight |  CGFloat | Нет | Описание |
|  minimumLineSpacing |  CGFloat | Нет | Описание |
|  minimumInteritemSpacing |  CGFloat | Нет | Описание |
|  numberOfItemsPerLine |  Int | Нет | Описание |
|  numberOfLines |  Int | Нет | Описание |
|  keyboardType |  Int | Нет | Описание |
|  bounces |  Bool | Нет | Описание |
|  contentInset |  ContainerCoordinates | Нет | Описание |
|  showsVerticalScrollIndicator |  Bool | Нет | Описание |
|  showsHorizontalScrollIndicator |  Bool | Нет | Описание |
|  paginationEnabled |  Bool | Нет | Описание |
|  changeColor |  Bool | Нет | Описание |
|  cvCellRatio |  CGFloat | Нет | Описание |
|  scrollEnabled |  Bool | Нет | Описание |
|  blurColorTintAlpha |  CGFloat | Нет | Описание |
|  blurRadius |  CGFloat | Нет | Описание |
|  contentMode |  Int | Нет | Описание |
|  selectedIcon |  String | Нет | Описание |
|  selectedTextColor |  String | Нет | Описание |
|  isSelected |  Bool | Нет | Описание |

### ContainerCoordinates
Служит для позиционирования

```
{
  "top": CGFloat?,
  "bottom": CGFloat?,
  "left": CGFloat?,
  "right": CGFloat?,
  "paddings": [Padding]?,
  "width": CGFloat?,
  "height": CGFloat?,
  "useTopSafe": Bool?,
  "useBottomSafe": Bool?,
  "useSafeArea": Bool?,
  "heightEqualWidth": Bool?,
  "alignContainerId": Int?
}
```
#### Параметры

| Параметры | Тип | Обязательное | Описание |
| ----------- | ----------- | ----------- | ----------- |
| top |  CGFloat | Нет | Описание |
| bottom |  CGFloat | Нет | Описание |
| left |  CGFloat | Нет | Описание |
| right |  CGFloat | Нет | Описание |
| paddings |  [Padding] | Нет | Описание |
| width |  CGFloat | Нет | Описание |
| height |  CGFloat | Нет | Описание |
| useTopSafe |  Bool | Нет | Описание |
| useBottomSafe |  Bool | Нет | Описание |
| useSafeArea |  Bool | Нет | Описание |
| heightEqualWidth |  Bool | Нет | Описание |
| alignContainerId |  Int? | Нет | Описание |


