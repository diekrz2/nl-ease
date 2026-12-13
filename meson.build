project('nl-ease', 'c',
  version: '1.2',
  license: 'MIT',
  default_options: ['warning_level=1', 'prefix=/usr'])

elm   = dependency('elementary')
ecore = dependency('ecore')

executable('nl-ease',
  'src/main.c',
  'src/ui.c',
  'src/logic.c',
  'src/xrandr.c',
  'src/instance_lock.c',
  dependencies: [elm, ecore],
  install: true)

datadir = get_option('datadir')

install_data('data/nl-ease.desktop',
  install_dir: datadir / 'applications')

install_data('data/icon/icon.png',
  install_dir: datadir / 'icons/hicolor/128x128/apps',
  rename: 'nl-ease.png')

subdir('po')

# Optional: remove per-user files after "ninja uninstall"
run_target('purge-config',
  command: ['sh', '-c', 'if [ -n "$SUDO_USER" ]; then H=$(getent passwd "$SUDO_USER" | cut -d: -f6); else H=$HOME; fi; D="$H/.config/nl-ease"; rm -f "$D/nl-ease.conf" "$D/nl-ease.lock" "$D/nl-ease-daemon.lock" "$D/nl-ease.pid"; rmdir "$D" 2>/dev/null || true'])
