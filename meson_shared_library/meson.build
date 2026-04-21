
project('c++ foolib', 'cpp',
  version : '1.0.0',
  license : 'MIT')

# 添加全局编译器参数
add_global_arguments('-DSOME_TOKEN=value', language : 'cpp')


# 查找外部依赖 (GLib)
glib_dep = dependency('glib-2.0', required : true)  # required: true 表示必须找到，否则构建失败


# 声明包含目录
inc = include_directories('include')


# 递归处理子目录
subdir('include')
subdir('src')
subdir('test')


# 导入 pkgconfig 模块
pkg_mod = import('pkgconfig')

# 生成 .pc 文件
pkg_mod.generate(
  libraries : foolib,
  version : '1.0',
  name : 'libfoobar',
  filebase : 'foobar',
  description : 'A Library to barnicate your foos.'
)
