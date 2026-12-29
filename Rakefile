# frozen_string_literal: true

require 'bundler/gem_tasks'
require 'rb_sys/extensiontask'
require 'shellwords'

SUPPORTED_NATIVE_PLATFORMS = %w[
  arm64-darwin
  x86_64-darwin
  aarch64-linux
  x86_64-linux
  x86_64-linux-musl
].freeze

GEMSPEC = Gem::Specification.load('chrono_machines.gemspec')

native_ext = RbSys::ExtensionTask.new('chrono_machines_native', GEMSPEC) do |e|
  e.lib_dir = 'lib/chrono_machines_native'
  e.tmp_dir = 'tmp/rb_sys'
  e.cross_platform = SUPPORTED_NATIVE_PLATFORMS if ENV.key?('RUBY_TARGET')
end

# A single-version cross build stages its binary at the host binary's path,
# which the gem package depends on, so packaging would also compile for the
# host and fail where the host linker can't target the platform.
if ENV.key?('RUBY_TARGET')
  host_binary = "#{native_ext.lib_dir}/#{native_ext.name}.#{RbConfig::CONFIG['DLEXT']}"
  Rake::Task[host_binary].clear_prerequisites if Rake::Task.task_defined?(host_binary)
end

desc 'Run the Ruby tests with padded_cell'
task :ruby_test do
  files = ENV.fetch('TEST', '').split(',')
  sh 'padded_cell', *files, *Shellwords.split(ENV.fetch('TESTOPTS', ''))
end

task test: %i[compile ruby_test]

task :rbs do
  sh 'rbs', '-I', 'sig', 'validate'
end
task default: %i[test rbs]

Dir[File.join(__dir__, 'tasks/*.rake')].sort.each { |f| load f }
