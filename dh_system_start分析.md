`#!/usr/bin/perl -w`

`=head1 NAME`

`dh_systemd_start - start/stop/restart systemd unit files`
`开始 停止 重启 系统服务文件`

`=cut`

`use strict;`
`use warnings;`
`use Debian::Debhelper::Dh_Lib;  #引入软件包`
`use File::Find;`
`use Cwd qw(getcwd abs_path);`

`our $VERSION = DH_BUILTIN_VERSION;`


`if (not compat(10)) {`
        `error("dh_systemd_start is no longer used in compat >= 11, please use dh_installsystemd instead");`
`}`

`$dh{RESTART_AFTER_UPGRADE} = 1 if not compat(9);`

`init(options => {`
        `"r" => \$dh{R_FLAG},`
        `'no-stop-on-upgrade' => \$dh{R_FLAG},`
        `"no-restart-on-upgrade" => \$dh{R_FLAG},`
        `"no-start" => \$dh{NO_START},`
        `"R|restart-after-upgrade!" => \$dh{RESTART_AFTER_UPGRADE},`
        `"no-also" => \$dh{NO_ALSO},`
`});`

`# Extracts the Also= or Alias= line(s) from a unit file.`
`# In case this produces horribly wrong results, you can pass --no-also, but`
`# that should really not be necessary. Please report bugs to`
`# pkg-systemd-maintainers.`
`sub extract_key {`
        `my ($unit_path, $key) = @_;`
        `my @values;`

        `return if $dh{NO_ALSO};`

        `open(my $fh, '<', $unit_path) or error("Cannot open($unit_path) for extracting the Also= line(s): $!");`

        `while (my $line = <$fh>) {`
                `chomp($line); #chomp只删除\n。`

                `# The keys parsed from the unit file below can only have`
                `# unit names as values. Since unit names can't have`
                `# whitespace in systemd, simply use split and strip any`
                `# leading/trailing quotes. See systemd-escape(1) for`
                `# examples of valid unit names.`
                `if ($line =~ /^\s*$key=(.+)$/i) {`
                        `for my $value (split(/\s+/, )) {`
                                `$value =~ s/^(["'])(.*)\g1$//;`
                                `push @values, $value;`
                        `}`
                `}`
        `}`
        `close($fh);`
        `return @values;`
`}`


`# PROMISE: DH NOOP WITHOUT tmp(lib/systemd/system)`

`my %requested_files = map { basename($_) => 1 } @ARGV;  #将参数进行map hash。`
`my %installed_files;`

`foreach my $package (@{$dh{DOPACKAGES}}) {  #avahi-daemon`
        `my $tmpdir = tmpdir($package);  #debian/avahi-daemon`
        `my @installed_units;`
        `my @units;`
        `my %aliases;`

        `my $oldcwd = getcwd();  #获取当前路径current dir`
        `find({   #find 第一个参数是函数名，第二个参数是路径。`
                `wanted => sub {`
                        `my $name = $File::Find::name;`
                        `return unless -f;`
                        `return unless $name =~ m,^\Q${tmpdir}\E/lib/systemd/system/[^/]+$,;`
                        `if (-l) {`
                                `my $target = abs_path(readlink());`
                                `$target =~ s,^\Q${oldcwd}\E/,,g;`
                                `$aliases{$target} = [ $_ ];`
                        `} else {`
                                `push @installed_units, $name;`
                        `}`
                `},`
        `}, "${tmpdir}/lib/systemd/system") if -d "${tmpdir}/lib/systemd/system"; #如果tmpdir目录存在。`
        `chdir($oldcwd);  #切换目录`

        `# Handle either only the unit files which were passed as arguments or`
        `# all unit files that are installed in this package.`
        `my @args = @ARGV > 0 ? @ARGV : @installed_units;  # 判断是否有传入的参数，如果有，则用argv，如果没有，则用installed_units.`

        `# support excluding units via -X`
        `foreach my $x (@{$dh{EXCLUDE}}) {  #这个没有被执行到`
                `@args = grep !/(^|\/)$x$/, @args;  #@args=avahi-daemon.service   avahi-daemon.socket。`
        `}`

        `# This hash prevents us from looping forever in the following while loop.`
        `# An actual real-world example of such a loop is systemd’s`
        `# systemd-readahead-drop.service, which contains`
        `# Also=systemd-readahead-collect.service, and that file in turn`
        `# contains Also=systemd-readahead-drop.service, thus forming an endless`
        `# loop.`
        `my %seen;  #定义哈希`

        `# We use while/shift because we push to the list in the body.`
        `while (@args) {`
                `my $name = shift @args;  #debian/avahi-daemon/lib/systemd/system/avahi-daemon.service debian/avahi-daemon/lib/systemd/system/avahi-daemon.socket`
                `my $base = basename($name); #avahi-daemon.service`

                `# Try to make the path absolute, so that the user can call`
                `# dh_installsystemd bacula-fd.service`
                `if ($base eq $name) {`
                        `# NB: This works because @installed_units contains`
                        `# files from precisely one directory.`
                        `my ($full) = grep { basename($_) eq $base } @installed_units;`
                        `if (defined($full)) {`
                                `$name = $full;`
                        `} elsif (not exists($requested_files{$base})) {`
                                `warning(qq|Could not find "$name" in the /lib/systemd/system directory of $package. | .`
                                        `qq|This could be a typo, or using Also= with a service file from another package. | .`
                                        `qq|Please check carefully that this message is harmless.|);`
                        `} else {`
                                `# Ignore an explicitly requested file that is missing; happens when we are acting on`
                                `# multiple packages and only a subset of them have the unit file.`
                                `next;`
                        `}`
                `}`

                `$installed_files{$base} = 1 if exists($requested_files{$base});  #如果requested_files中存在某个文件，就要将该文件设置为将要install状态。`

                `# Skip template service files like e.g. getty@.service.`
                `# Enabling, disabling, starting or stopping those services`
                `# without specifying the instance (e.g. getty@ttyS0.service) is`
                `# not useful.`
                `if ($name =~ /\@/) {  #判断$name是否匹配@字符，如果匹配，那么next跳过下面的代码`
                        `next;`
                `}`

                `# Handle all unit files specified via Also= explicitly.`
                `# This is not necessary for enabling, but for disabling, as we`
                `# cannot read the unit file when disabling (it was already`
                `# deleted).`
                `my @also = grep { !exists($seen{$_}) } extract_key($name, 'Also');`
                `$seen{$_} = 1 for @also;`
                `@args = (@args, @also);`

                `push @{$aliases{$name}}, $_ for extract_key($name, 'Alias');`
                `my @sysv = grep {`
                                `my $base = $_;`
                                `$base =~ s/\.(?:mount|service|socket|target|path)$//g; #将base去匹配后面的这个模式。`
                                `-f "$tmpdir/etc/init.d/$base"`
                        `} ($base, @{$aliases{$name}});`
                `if (@sysv == 0 && !grep { $_ eq $name } @units) {`
                        `push @units, $name;`
                `}`
        `}`

        `next if @units == 0;   #如果units=0，next 不会向下执行，从while处重新执行。`

        `# Wrap the basenames in '' to preserve \x2d when the shell parses the`
        `# name.  (#764730)`
        `my $unitargs = join(' ', sort map { q{'} . basename($_) . q{'} } @units);   #对units进行处理`
        `# The $package and $sed parameters are always the same.`
        `# This wrapper function makes the following logic easier to read.`
        `my $sd_autoscript = sub {`
                `my ($script, $filename, $restart_action) = @_;   #分别连续赋值`
                `my $replace = {`
                        `'UNITFILES' => $unitargs,`
                        `'RESTART_ACTION' => $restart_action // '',`
                `};`
                `autoscript($package, $script, $filename, $replace);`
        `};`

        `if ($dh{RESTART_AFTER_UPGRADE}) {`
                `my ($snippet, $restart_action);`
                `if ($dh{NO_START}) {`
                        `$snippet = 'postinst-systemd-restartnostart';`
                        `$restart_action = 'try-restart';`
                `} else {`
                        `$snippet = 'postinst-systemd-restart';`
                        `$restart_action = 'restart';`
                `}`
                `$sd_autoscript->("postinst", $snippet, $restart_action);`
        `} elsif (!$dh{NO_START}) {`
                `# We need to stop/start before/after the upgrade.`
                `$sd_autoscript->("postinst", "postinst-systemd-start");`
        `}`

        `$sd_autoscript->("postrm", "postrm-systemd-reload-only");`

        `if ($dh{R_FLAG} || $dh{RESTART_AFTER_UPGRADE}) { #是否有值`
                `# stop service only on remove`
                `$sd_autoscript->("prerm", "prerm-systemd-restart");`
        `} elsif (!$dh{NO_START}) {`
                `# always stop service`
                `$sd_autoscript->("prerm", "prerm-systemd");`
        `}`
`}`

`if (%requested_files) {`
        `my $any_missing = 0;`
        `for my $name (sort(keys(%requested_files))) {  #获取requested_files哈希表的key。 然后进行排列。  赋值给name。`
                `if (not exists($installed_files{$name})) {  #如果name不再 installed_files哈希表中，则报错。`
                        `warning(qq{Requested unit "$name" but it was not found in any package acted on.});`
                        `$any_missing = 1;`
                `}`
        `}`
        `error("Could not handle all of the requested services") if $any_missing;  #如果有任何包缺失，则报错不能处理所有要求的service。`
`}`
