testexe = executable('testexe',
  'footest.cpp',
  include_directories : inc,
  link_with : foolib      # 链接内部库
)

# 定义单元测试
test('foolib test', testexe)
