* [William Fiset on YouTube](https://www.youtube.com/channel/UCD8yeTczadqdARzQUp29PJw)
* [Gaurav Sen on YouTube](https://www.youtube.com/channel/UCRPMAqdtSgd0Ipeef7iFsKw)
* [Grokking the System Design Interview (Educative.io)](https://www.educative.io/courses/grokking-the-system-design-interview)
* [Grokking the Coding Interview: Patterns for Coding Questions (Educative.io)](https://www.educative.io/courses/grokking-the-coding-interview)
* [Grokking Dynamic Programming Patterns for Coding Interviews (Educative.io)](https://www.educative.io/courses/grokking-dynamic-programming-patterns-for-coding-interviews)
* [LeetCode](https://leetcode.com)
* [HackerRank](https://hackerrank.com)

---

* https://github.com/cs-cordero/interview-prep
* https://interviewing.io/airbnb-interview-questions
* https://ravisystemdesign.substack.com/archive
* https://www.tryexponent.com/guides/airbnb-swe-interview?ref=exponent-blog.ghost.io
* https://www.designgurus.io/answers/detail/how-to-prepare-for-airbnb-interview-leetcode
* Staff Eng interview experience http://t.ly/YOM1T
  * https://github.com/donnemartin/system-design-primer
* https://redis.io/glossary/rate-limiting -- https://redis.io/glossary/
* https://github.com/hxu296/leetcode-company-wise-problems-2022?tab=readme-ov-file#airbnb

---

* Terraform and Kubernetes
* TFX diagram https://www.tensorflow.org/tfx
  * ExampleGen - StatisticsGen/SchemaGen - Transform - Tuner/Trainer - InfraValidator/Evaluator - Pusher
* RL questions https://chatgpt.com/share/6776ca68-151c-800a-b398-ca85e755b52a
  * On-policy and off-policy algorithm, Q-learning, SARSA, Deep Q-Networks.

---

* [token-bucket](https://www.rdiachenko.com/posts/arch/rate-limiting/token-bucket-algorithm/) vs. [leaky-bucket](https://www.rdiachenko.com/posts/arch/rate-limiting/leaky-bucket-algorithm/) -- flexible, burst-friendly vs. strict, constant output rate.

```java
import java.time.Clock;
import java.time.Duration;
import java.util.HashMap;
import java.util.Map;

public class LeakyBucketRateLimiter {
  private final int capacity;
  private final Duration period;
  private final int leaksPerPeriod;
  private final Clock clock;
  private final Map<String, LeakyBucket> userLeakyBucket = new HashMap<>();

  public LeakyBucketRateLimiter(int capacity, Duration period, int leaksPerPeriod, Clock clock) {
    this.capacity = capacity;
    this.period = period;
    this.leaksPerPeriod = leaksPerPeriod;
    this.clock = clock;
  }

  public boolean allowed(String userId) {
    LeakyBucket bucket = userLeakyBucket.computeIfAbsent(userId,
        k -> new LeakyBucket(clock.millis(), 0));
    bucket.leak();
    return bucket.processed();
  }

  private class LeakyBucket {
    private long leakTimestamp;
    private long waterLevel;

    LeakyBucket(long leakTimestamp, long waterLevel) {
      this.leakTimestamp = leakTimestamp;
      this.waterLevel = waterLevel;
    }

    void leak() {
      long now = clock.millis();
      long elapsedTime = now - leakTimestamp;
      long elapsedPeriods = elapsedTime / period.toMillis();
      long leaks = elapsedPeriods * leaksPerPeriod;

      if (leaks > 0) {
        waterLevel = Math.max(0, waterLevel - leaks);
        leakTimestamp = now;
      }
    }

    boolean processed() {
      if (waterLevel < capacity) {
        ++waterLevel;
        return true;
      } else {
        return false;
      }
    }
  }
}
```