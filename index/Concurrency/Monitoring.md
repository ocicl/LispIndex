# Concurrency: Monitoring

1 libraries

---

## moira

**System Name:** `moira`

**Purpose:** Monitor and restart background threads.

**Why Use It:**
- **Thread Monitoring**: Monitor background thread health
- **Auto-Restart**: Automatically restart crashed threads
- **Thread IDs**: Support for thread identification
- **Linux Support**: Enhanced Linux thread ID support with Osicat
- **Lightweight Option**: Light version without Osicat dependency
- **Error Handling**: Graceful thread failure handling
- **Garbage Collection**: Uses trivial-garbage for cleanup

**Best For:** Long-running applications needing robust background thread management with automatic recovery from failures.

**ocicl recipes:** [moira](https://github.com/ocicl/moira/blob/master/README.org)

**ocicl registry names:** `moira`

---
