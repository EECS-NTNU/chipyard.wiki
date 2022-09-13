#relevant tutorial: https://chipyard.readthedocs.io/en/latest/Chipyard-Basics/Initial-Repo-Setup.html

# install dependencies for chipyard under ubuntu [chipyard-deps.sh](scripts/chipyard-deps.sh)
./chipyard-deps.sh

# install dependencies for chipyard under ubuntu 22.04 [chipyard-deps-ubuntu-22.04.sh](scripts/chipyard-deps-ubuntu-22.04.sh)
./chipyard-deps-ubuntu-22.04.sh

git clone https://github.com/ucb-bar/chipyard.git
cd chipyard
# initialize submodules 
./scripts/init-submodules-no-riscv-tools.sh
# install risc-v toolchain
./scripts/build-toolchains.sh

# generate the default Rocket SoC in debug (waveform) mode
source ~/git/chipyard/env.sh
cd sims/verilator
make debug
# a bit more elaborate:
# run tests for RocketConfig:
make -j6 run-fast CONFIG=RocketConfig
# run binary test.elf (needs to be provided...)
make -j6 run-binary-debug BINARY=test.elf CONFIG=RocketConfig


# setting up intellij:
* file -> new project from existing source -> select build.sbt in chipyard dir -> sbt
  -> use sbt for: project reload
  -> use sbt for: build
  -> to work around sbt.workspace issue pass  -Dsbt.sourcemode=true -Dsbt.workspace=/home/david/git/chipyard/tools to VM params - adjusted to you chipyard path
![intellij](images/intellij.png)
# now hopefully intellij should index things properly

# use gtkwave (waveform viewer) to debug!
sudo apt install gtkwave
# to get disassembly in gtkwave:
![waveform](images/waveform-dasm.png)

The magical solution is data format -> translation filter process - there you can provide gtkw-dasm, the binary that reads lines from stdin and outputs translations.
[gtkw-dasm](scripts/gtkw-dasm) ([source](https://github.com/davidmetz/riscv-isa-sim/tree/gtkw-dasm)) is the modified spike-dasm version I am using.
Once everything is set up nicely gtkw can save that profile, so you don't need to arrange all the singles again next time.
