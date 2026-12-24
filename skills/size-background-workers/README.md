# Size a first background worker

Use a short trace to see which export misses its deadline and whether
another worker would help. The skill uses only timings you provide in
chat. It requests no permissions and starts no jobs.

Review [SKILL.md](SKILL.md) before installing for the default agent.

```sh
zeroclaw skills install size-background-workers --agent default
zeroclaw skills list --agent default
```

To remove this skill from that agent, use
`zeroclaw skills remove size-background-workers --agent default`.

## Try a burst of three reports

> My API must reply in one second. Three reports arrive together. Each
> takes 90 seconds, must survive a restart and is due 150 seconds after
> its request. Could one, two or three idle slots handle that?

| Slots | Finish times (seconds) | Late reports | Longest wait + run |
| --- | --- | --- | --- |
| 1 | 90, 180, 270 | 2 | 270 s |
| 2 | 90, 90, 180 | 1 | 180 s |
| 3 | 90, 90, 90 | 0 | 90 s |

Two slots offer 300 seconds of capacity for 270 seconds of work. But
the third report still waits 90 seconds to start and finishes 30 seconds
late. If its request arrives 30 seconds later instead, it finishes exactly
on its own deadline with two slots. Neither case includes delivery overhead.

Primitive Systems adapted its MIT-licensed `primitive-background-jobs`
guide for ZeroClaw. For a second check with uneven run times, see the
[six-report replay](https://github.com/primitivesystemsdev/examples/blob/5ea2bebce5451fe5a011cf17eb5315098b7296cd/docs/how-many-background-workers.md).

## License

```text
MIT License

Copyright (c) 2026 Agentic Commerce Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
