---
name: wakeup
description: Set timers that wake this session at given times to start or resume work.
argument-hint: <time>[, <time>...] [instruction]
disable-model-invocation: true
---

# Wakeup

**User input**: $ARGUMENTS

The user gives one or more times and, optionally, an instruction. At each time, this session should wake up and start or continue the work. Typical reasons: start work overnight, wait for something outside the session, or resume after the usage limit resets. In the last case the user sets the timers in advance, for times after the reset, and the work may stop at any point before then.

1. Get the current local date and time from the shell. Take each time as its next occurrence in local time (`23:05`, `4:10am`, `+90m`, `tomorrow 9:00`).
2. Write one short wake-up prompt. By the time it fires, the conversation may have been compacted, so the prompt must:
   - name the task by its goal: the user's instruction if they gave one, otherwise the work this session is doing. Don't say what is left of it: that is known only when the timer fires, and the woken Claude works it out;
   - say what to read before resuming: the plan, task list, notes, branch, logs or job IDs where the task's progress is recorded;
   - tell the woken Claude to work out from those where the task stands, without repeating actions that have outside effects (pushes, job submissions, messages);
   - tell it that the user is probably away, so it keeps working and stops only for decisions that are the user's to make;
   - tell it that if the task is already finished, it says so in one line and cancels the remaining timers with this prompt (CronList, CronDelete).
3. Set one CronCreate timer per time, all with the same prompt, with `recurring: false` and the minute, hour, day of month and month pinned. If a time falls on minute :00 or :30, set it one minute later, because the scheduler may fire timers on those minutes up to 90 seconds early.
4. Reply with each timer's run time as the tool reports it, and stop. Don't start the work now unless the user asks.
