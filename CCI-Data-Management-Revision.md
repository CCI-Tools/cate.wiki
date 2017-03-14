Current `DataSource` API:


    class DataSource(metaclass=ABCMeta):

        @abstractmethod
        def open_dataset(self,
                         time_range: Tuple[datetime, datetime]=None,
                         protocol: str=None) -> xr.Dataset:
            pass

        def sync(self,
                 time_range: Tuple[datetime, datetime]=None,
                 protocol: str=None,
                 monitor: Monitor=Monitor.NONE) -> Tuple[int, int]:
            pass


Here are some suggestions how to improve the API and make it more appropriate wrt our current needs.

The most important concept change is that we would like to replace the implicit data source synchronization by an explicit creation of local data sources.

### 1. Replace `sync` by `make_local`

For this, the `DataSource` method `sync` shall be replaced by `make_local` and shall receive a new parameter `local_id`. The general contract is to generate a new local data source from an existing one which is usually remote but may also be another local one. The new local data source is implicitly added to the data store `local`.

### 2. Add new, optional subset parameters

Furthermore we'd like to add two new parameters to both `DataSource` methods `open_dataset` and `make_local`:

* `region` - a polygon-like geometry for spatial subsets. If None, we mean global.
* `variable_names` - a list of variables names. If None, we mean all.

### 3. Use new types

We'd also like to use the new *Like* types for the `time_range`, `region`, `variable_names` parameters.

### 4. Generalize toward CDM

`open_dataset` and  `make_local` should also work with vector data, not only `xarray` datasets and netCDF files.

### 5. API and implementations changes

Considering point 1 to 4, here is the new `DataSource` API:

    class DataSource(metaclass=ABCMeta):

        @abstractmethod
        def open_dataset(self,
                         time_range: DateRangeLike = None,
                         region: PolygonLike = None,
                         var_names: VariableNamesLike = None,
                         protocol: Optional[str] = None) -> Any:
            pass

        @abstractmethod
        def make_local(self,
                       local_name: str,
                       time_range: DateRangeLike = None,
                       region: PolygonLike = None,
                       var_names: VariableNamesLike = None,
                       protocol: Optional[str] = None,
                       monitor: Monitor=Monitor.NONE) -> DataSource:
            pass

