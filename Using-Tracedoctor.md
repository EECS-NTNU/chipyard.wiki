Tracedoctor was developed by the legendary Björn Gottschall in order to help profile the execution of benchmarks on BOOM, and thereby make a perfect reference model for performance profiling. However, this can also be used in order to trace out information from FireSim configurations in a more generic manner. This guide will show you what to modify and where, and how to process your data in a useful way. 

## What is tracedoctor?
Tracedoctor is an interface for tracing data out of FireSim runs, that comes with a suite of pre-defined useful configurations. Tracedoctor will cycle by cycle write out whatever data you tell it to, and then will process this data with a defined worker that can handle events or write the data directly into binaries. This can be used to calculate events, or debug when you are unable to get full waveforms due to the problem being isolated to a small part of execution.

## What git versions?
Writing this guide, I am currently on the following github branches and commits:
chipyad: eecs/shadow-binding - c8dc31b7b5a8a7aac943fa76c39efc1a1d4d7f66
firesim: eecs/shadow-binding - b2a065af98f5bbe77814ebae8c293103e5e81f29
boom:    eecs/shadow-binding - 2873486cea09c18d745eec8473161316d44b3abb

## Configuring Tracedoctor
Tracedoctor will write out whatever data you tell it to. You write this directly to the .bits field of io.traceDoctor. If the .valid bit is set to high of the same io interface, Tracedoctor will write out the bits data that cycle. If the .valid bit is low, Tracedoctor will not write any data. It is recommended to define your own TraceBundle somewhere in core.scala that holds all the fields you want, and then drive a register with this information. For example:

```
class TraceBundle(implicit p: Parameters) extends BoomBundle {

  val traceTimestamp = UInt(64.W)
 
  val ldq_head = UInt(ldqAddrSz.W)
  val ldq_tail = UInt(ldqAddrSz.W)
}
```
```
val traceData = Reg(new TraceBundle)

traceData.traceTimestamp        := traceTimestamp(63, 0).pad(64)
traceData.ldq_head              := io.lsu.ldq_head
traceData.ldq_tail              := io.lsu.ldq_tail
```
```
io.traceDoctor.valid := true.B
io.traceDoctor.bits := traceData.asUInt.asBools
```
This will write out the timestamp, ldq_head and ldq_tail every cycle, as the valid bit is always high. You can extend TraceDoctor with any amount of signals to make it write out, up to a total bitWidth of 512. In order to make TraceDoctor work, you need to ensure that your bits match. This means checking the if (io.traceDoctor.traceWidth >= $1) to ensure that $1 is equal to the size of your traceBundle. Also in /generators/chipyard/src/main/scala/config/fragments the class WithTraceDoctorIO(traceWidth: Int = $1), $1 must also be equal to the size of your traceBundle. 

## Running tracedoctor
After building your firesim bitstream and flashing the board, you need to tell the firesim execution to actually use tracedoctor. For my work, I used the following
`./FireSim-alveo +permissive +mm_relaxFunctionalModel_0=0 +mm_writeMaxReqs_0=10 +mm_readMaxReqs_0=10 +mm_writeLatency_0=30 +mm_readLatency_0=30 +slotid=af +blkdev0=/cluster/home/amundbk/Benchmarks/Spec2017/spec2017-test.img +tracedoctor-trigger=tracerv +tracedoctor-buffer=256,8 +tracedoctor-worker=filer,file:trace.zst +trace-start=0 +trace-end=-1 +trace-select=1 +tracefile=test.txt +permissive-off /cluster/home/amundbk/Benchmarks/Spec2017/spec2017-test-bin`
Tracedoctor piggybacks off of tracerv configuration to run when told (tracedoctor-trigger=tracerv). This config sets up a filer (write to file) as a worker, names the file (trace.zst, .zst ensures it is saved in compressed format), says that tracing should start from the beginning (trace-start=0), and that tracing should never terminate (trace-end=-1). The trace-slect=1 argument additionally enables TracerV to run with instruction tracing, which is useful to get the PC of last committed instructions. I tend to enable TracerV whenever I enable TraceDoctor. Not providing a trace-select option should disable trace-select. 

##