### Files
The graph dataset has the following structure
```
graph_dataset    
│
└───no_ast
│   │───common_call_seq.bz2
│   │───common_edges.bz2
│   │───common_function_variable_pairs.bz2
│   │───common_nodes.bz2
│   │───common_source_graph_bodies.bz2
│   └───node_names.bz2
│   
└───with_ast
    │───common_call_seq.bz2
    │───common_edges.bz2
    │───common_function_variable_pairs.bz2
    │───common_nodes.bz2
    │───common_source_graph_bodies.bz2
    └───node_names.bz2
```

`no_ast` contains graph built from global relationships only. `with_ast` contains graph with AST nodes and edges. Two main files for building the graph are `common_nodes.bz2` and `common_edges.bz2`. The files are stored as pickled pandas table (read with `pandas.read_pickle`) and probably not portable between platforms. One can view the content by converting table into the `csv` format
```bash
python $SCT/SourceCodeTools/code/data/sourcetrail/pandas_format_converter.py common_nodes.bz2 csv
```

Table `common_nodes.bz2` has columns 
```csv
id,type,serialized_name,mentioned_in,string 
```
The first column is global node id, the second is node type, third is a node name. Column `mentioned_in` stores ids of functions where AT nodes have appeared. The column `string` has string representation for some of AST nodes.

Table `common_edges.bz2` has columns 
```csv
id,type,source_node_id,target_node_id,file_id,mentioned_in 
```
As with nodes, the column `mentined_in` stores id of a function where a given edge has appeared. By grouping edges with identical `mentioned_in` id one can get subgraphs for separate functions.

### Examples of graph built from AST
#### Module-level graph
```python
from Module import Number

def main():
    a = Number(4)
    b = Number(5)
    print(a+b)

main()
```
![img_2.png](figures/img_2.png)

#### Class-level graph
```python
class ExampleClass:
    def __init__(self, argument: int):
        """
        Initialize. Инициализация
        :param argument:
        """
        self.field = argument

    def method1(self) -> str:
        """
        Call another method. Вызов другого метода.
        :return:
        """
        return self.method2()

    def method2(self) -> str:
        """
        Simple operations.
        Простые операции.
        :return:
        """
        variable1: int = self.field
        variable2: str = str(variable1)
        return variable2
```
![img_3.png](figures/img_3.png)

#### Method-level graph
```python
def __init__(self, argument: int):
        """
        Initialize. Инициализация
        :param argument:
        """
        self.field = argument
```
![img_5.png](figures/img_5.png)

```python
def method2(self) -> str:
        """
        Simple operations.
        Простые операции.
        :return:
        """
        variable1: int = self.field
        variable2: str = str(variable1)
        return variable2
```
![img_6.png](figures/img_6.png)

```python
def main():
    a = Number(4)
    b = Number(5)
    print(a+b)
```
![img_7.png](figures/img_7.png)