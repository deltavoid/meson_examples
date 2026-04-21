
foo_sources = ['source1.cpp', 'source2.cpp']

foolib = shared_library('foo',
  foo_sources,
  include_directories : inc,
  dependencies : glib_dep,
  install : true,         # 标记为需要安装
  version : '1.0.0'       # 设置库版本
)
