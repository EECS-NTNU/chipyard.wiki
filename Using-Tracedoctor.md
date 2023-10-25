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


> val traceData = Reg(new TraceBundle)
>
> traceData.traceTimestamp        := traceTimestamp(63, 0).pad(64)
> traceData.ldq_head              := io.lsu.ldq_head
> traceData.ldq_btc_head          := io.lsu.ldq_btc_head
> traceData.ldq_tail              := io.lsu.ldq_tail

> class TraceBundle(implicit p: Parameters) extends BoomBundle {
>
>  val traceTimestamp = UInt(64.W)
  
>  val ldq_head = UInt(ldqAddrSz.W)
>  val ldq_btc_head = UInt(ldqAddrSz.W)
>  val ldq_tail = UInt(ldqAddrSz.W)