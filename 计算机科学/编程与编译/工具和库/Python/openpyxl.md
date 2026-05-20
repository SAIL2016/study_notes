[python实现——处理Excel表格（超详细）_excel+python仓库管理系统 窗口可视化管理系统-CSDN博客](https://blog.csdn.net/weixin_44288604/article/details/120731317)

```py
workbook = load_workbook('./originalData/国家管网集团山东运维中心_山东省公司天然气管网生产运行日报表_20220131济青二线.xlsx')
print(workbook.sheetnames)  # 打印Excel表中的所有表
sheet = workbook['分线销气量']  # 选择工作表
print(sheet.dimensions)  # 获取表格的尺寸大小
# print(sheet)

cell1 = sheet['A1']  # 获取A1单元格的数据，A可小写
cell2 = sheet['P6']  # 获取B7单元格的数据

print(cell1.value, cell2.value)  # 山东省公司分线场站销气量 212.0852
print(sheet.merged_cells.ranges)
print(type(sheet.merged_cells.ranges))
# 错误示范
# print(cell1, cell2)  # <Cell '分线销气量'.A1> <Cell '分线销气量'.P8>

# .row 获取某个格子的行数；
# .columns 获取某个格子的列数；
# .coordinate 获取某个格子的坐标；
print(cell1.row, cell1.column, cell1.coordinate)  # 1 1 A1

cell = sheet['N8:AR8']  # 获取N8到AR8的数据
# 打印N8到AR8的数据
for i in cell:
    for j in i:
        print(j.value)
     
    
    
# 遍历合并单元格范围
for merged_cell_range in sheet.merged_cells.ranges:
    # 获取合并单元格范围的起始行、起始列、结束行、结束列
    start_row, start_col, end_row, end_col = merged_cell_range.bounds

    # 遍历合并单元格范围内的所有行
    for row in sheet.iter_rows(min_row=start_row, max_row=end_row, min_col=start_col, max_col=end_col):
        # 遍历每行中的所有单元格
        for cell in row:
            # 输出单元格的值
            print(cell.value)
```

MergedCell指已经被合并消失的单元格，而横跨多行多列的单元格仍属于普通单元格



```python
# 行索引（行号）是从 1 开始的
# 此处减1是因为sheet[6]是个元组，索引从0开始，而excel行列索引都是从1开始
for cell in sheet[6][index_time_start-1:]:
```

