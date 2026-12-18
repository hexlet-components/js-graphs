<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-graphs">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# js-graphs

[![CI](https://github.com/hexlet-components/js-graphs/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/js-graphs/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/js-graphs/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/js-graphs/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-graphs), образовательного проекта.

## Зачем это нужно

Работа с деревьями и графами: построение из списка связей, обход, сортировка. Нужна курсам, где важна структура данных, а не разбор конкретного формата.

Деревья представлены обычными вложенными массивами, поэтому их видно целиком в исходнике и легко сравнить глазами.

## Install

```sh
npm install @hexlet/graphs
```

## Usage example

```javascript
import {
  makeJoints, buildTreeFromLeaf, sortTree,
} from '@hexlet/graphs';

const tree = ['B', [
  ['D'],
  ['A', [
    ['C', [
      ['F'],
      ['E'],
    ]],
  ]],
]];

const joints = makeJoints(tree);
const transformed = buildTreeFromLeaf(joints);
// ['C', [
//   ['F'],
//   ['E'],
//   ['A', [
//     ['B', [
//       ['D'],
//     ]],
//   ]],
// ]];

sortTree(transformed);
// ['C', [
//   ['A', [
//     ['B', [
//       ['D'],
//     ]],
//   ]],
//   ['E'],
//   ['F'],
// ]];
```

For more information, see the [Full Documentation](https://github.com/hexlet-components/js-graphs/tree/master/docs)
