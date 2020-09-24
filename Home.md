### Vue+jd-element-ui项目开发过程中的点点滴滴
1. 父组件的一个多层对象由接口返回，子组件created时直接访问其某属性值为undefined，但是打印这个对象却能够看到这个属性的值是正常的=>解决方案：watch，handler里将newVal赋值给子组件待赋值的字段，然后deep：true即可