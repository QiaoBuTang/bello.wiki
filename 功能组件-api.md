# select 下拉框组件

## 使用方法

1. 基于 data-api 使用

    如果下拉框组件是进入页面就存在的而不是通过 JavaScript 异步插入的，那遵循以下步骤

    1. 准备 html 结构

        ```html
        <div class="demo" id="select-university">
            <h3>选择学校</h3>
            <div class="new-dropdown new-dropdown__demo" data-component="select-university" data-option-nolimit="[false, true]" data-option-maxlevel="3" data-name='[null, "university", "college"]' data-value='["", "5319c41fe4b0bc06f9cf4f42", "5319c41fe4b0bc06f9cf4f56"]'>
                <div class="dropdown__trigger" data-dropdown-role="trigger">
                    <span class="dropdown__indicator"></span>
                    <div class="icon dropdown__icon"></div>
                </div>
                <div class="dropdown__list dropdown__list--auto dropdown__list--theme-c">
                </div>
            </div>
        </div>
        ```

        因为`data-component="select-university"`的存在，系统会自动初始化组件的

## api(暂时只写针对选择学校组件的)

* `data-name`: Array

    example: [null, "university", "college"]

    data-name 用于组件决定组件自动插入的 input 的 name，如果为 null，则插入的 input 会自动忽略这个 field

* `data-value`: Array|不填

    example: ["", "5319c41fe4b0bc06f9cf4f42", "5319c41fe4b0bc06f9cf4f56"]

    组件的初始值，按照选择多级菜单的顺序填写，一般用于表单的回填