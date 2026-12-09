# return 0;

Deck: 20250130b (`20250130b.pdf`), pages 1-8.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20250130b

![page 1](pages/p001.jpg)

````text
                                  Advanced Operating Systems - Part B, Jan. 30, 2025

                                           Exercises and solutions
    Exercise 1 — Kernel programming (Points 8)

    You are asked to complete a Linux kernel module that exposes a device called /dev/totp. When processes use
    this device, they typically first write a key k as a base 32 encoded string while, when reading from it, they receive
    a 6 digit TOTP computed from the latest key written from a process and a timestamp that changes every 30
    seconds.

1   echo 'HSJKKAHSJKAKJSKJAKJS' > /dev/totp
2   head -c 6 /dev/totp # result 617261
3   head -c 6 /dev/totp # after 30 seconds, result: 738128

    Question 1.1 (Points 3)
    Complete the following initialisation of the driver and the timer callback (don’t bother about .read and .write,
    you are going to write them in the next questions). Among other things, the driver must setup a timer which
    updates current_timestamp (CT ) as;                            
                                                             T − T0
                                                     CT =
                                                               TX
    where:

        • TX is 30 second (PERIOD)

        • T is the amount of seconds since the Unix epoch (it can be derived by the value returned by ktime_get_real())

        • T0 , if you use ktime_get_real(), is 0

    The timer must update CT every TX seconds with the value of T . So, for example, if the current time T is 157
    secs, the counter will be updated to CT = b157/30c = 5

    #define DEVICE_MAJOR 240
    #define MAX_KEY_LENGTH 256
    #define PERIOD 30

    static struct hrtimer totp_timer;
    static u64 current_timestamp = 0;
    static unsigned char stored_key[MAX_KEY_LENGTH];
    static size_t stored_key_length = 0;

    static enum hrtimer_restart totp_timer_callback(struct hrtimer *timer) {

    }

    static const struct file_operations totp_fops = {
        .owner = THIS_MODULE, .read = totp_read, .write = totp_write};

    static int __init totp_init(void) {
````

## p. 2: return 0;

![page 2](pages/p002.jpg)

````text
    return 0;
}

Solution
See final question

Question 1.2 (Points 3)
Complete the device .write operation so that the base 32 decoded value of the key k is stored in stored_key
and its length in stored_key_length. base32_to_binary is a an existing function that you can use:

// binary_out and bytes_len are an output of base32_to_binary
int base32_to_binary(const char *base32_str, size_t base32_len,
                     unsigned char *binary_out, size_t *bytes_len);

static ssize_t totp_write(struct file *file, const char __user *user_buffer,
                          size_t count, loff_t *ppos) {

}

Solution
See final question.

Question 1.3 (Points 2)
Complete the device .read operation so that it works according to the requirements. In particular, the 6 digit
TOTP code is computed as: T OT P = HOT P (k, CT ) where HOT P is an HMAC-based OTP function. Assume
that the HOTP function exists and is called compute_hotp (it returns, in hotp_out, a string with the six digits).

int compute_hotp(const unsigned char *key, unsigned int key_length, u64 current_timestamp,
                 unsigned char *hotp_out);

static ssize_t totp_read(struct file *file, char __user *user_buffer,
                         size_t count, loff_t *ppos) {
  char hotp_output[20];
````

## p. 3: }

![page 3](pages/p003.jpg)

````text
     }

     Solution
     Note, the following solution contains two things that you were not required to write:

         • the implementation of compute_hotp and base32_to_binary

         • spinlocks to protect concurrent access in process context (as well has cross-context interrupt/process)
           on current_timestamp and stored_key. Note that current_timestamp is manipulated in the timer handler
           (interrupt context), so it must be protected with the IRQ save/restore variant.

1    #include "linux/printk.h"
2    #include "linux/spinlock.h"
3    #include "linux/spinlock_types.h"
4    #include "linux/time.h"
5    #include <crypto/hash.h>
6    #include <linux/crypto.h>
7    #include <linux/fs.h>
8    #include <linux/hrtimer.h>
9    #include <linux/init.h>
10   #include <linux/kernel.h>
11   #include <linux/module.h>
12   #include <linux/random.h>
13   #include <linux/scatterlist.h>
14   #include <linux/string.h>
15   #include <linux/workqueue.h>
16

17   int hmac_sha1_sync(const u8 *key, size_t key_len, const u8 *data,
18                      size_t data_len, u8 *hmac_result);
19

20   int compute_hotp(const unsigned char *key, unsigned int key_length, u64 counter,
21                    unsigned char *hotp_out);
22

23   int base32_to_binary(const char *base32_str, size_t base32_len,
24                        unsigned char *binary_out, size_t *bytes_len);
25

26   #define DEVICE_MAJOR 240 // Choose an unused major number
27   #define MAX_KEY_LENGTH 256
28   #define PERIOD 30
29

30   static struct hrtimer totp_timer;
31   static u64 current_timestamp = 0;
32   static unsigned char stored_key[MAX_KEY_LENGTH];
33   static size_t stored_key_length = 0;
34

35   // The exam did not require to put spinlocks for simplicity. The following aims
36   // to be a comprehensive solution so it uses spinlocks to protect concurrent
37   // access on current_timestamp and stored_key. Note that current_timestamp is
38   // manipulated in the timer handler (interrupt context), so it must be protected
39   // with the IRQ variant.
40

41   static spinlock_t _sl_current_timestamp;
42   static spinlock_t _sl_stored_key;
43

44   static enum hrtimer_restart totp_timer_callback(struct hrtimer *timer) {
````

## p. 4: 45       ktime_t now = ktime_get_real();

![page 4](pages/p004.jpg)

````text
45       ktime_t now = ktime_get_real();
46

47       spin_lock(&_sl_current_timestamp);
48       current_timestamp = ktime_to_ms(now) / 1000 / PERIOD;
49       spin_unlock(&_sl_current_timestamp);
50

51       pr_info("Current time timestamp: %lld\n", current_timestamp);
52       hrtimer_forward_now(timer, ktime_set(PERIOD, 0));
53       return HRTIMER_RESTART;
54   }
55

56   static ssize_t totp_read(struct file *file, char __user *user_buffer,
57                            size_t count, loff_t *ppos) {
58     char hotp_output[20];
59     int c;
60     unsigned long flags;
61     // Compute HOTP using stored key and current timestamp
62     pr_info("Invoking compute_hotp (user asked %ld digits)\n", count);
63

64       spin_lock_irqsave(&_sl_current_timestamp, flags);
65       spin_lock(&_sl_stored_key);
66

67       compute_hotp(stored_key, stored_key_length, current_timestamp, hotp_output);
68

69       spin_unlock(&_sl_stored_key);
70       spin_unlock_irqrestore(&_sl_current_timestamp, flags);
71

72       pr_info("Invoked compute_hotp\n");
73       hotp_output[6] = '\n';
74       if ((c = copy_to_user(user_buffer, hotp_output, 7))) {
75         pr_info("Was not able to write %d characters \n", c);
76         return -EFAULT;
77       }
78

79       return count;
80   }
81

82   static ssize_t totp_write(struct file *file, const char __user *user_buffer,
83                             size_t count, loff_t *ppos) {
84     char base32_input[MAX_KEY_LENGTH];
85     char binary_key[MAX_KEY_LENGTH];
86     size_t byte_length;
87

88       if (count > MAX_KEY_LENGTH)
89         return -EINVAL;
90

91       if (copy_from_user(base32_input, user_buffer, count))
92         return -EFAULT;
93

94       pr_info("Received key: %s\n", base32_input);
95

96       // Convert base32 to binary
97       base32_to_binary(base32_input, count, binary_key, &byte_length);
98

99       pr_info("Converted into a %lu bytes array\n", byte_length);
````

## p. 5: 100

![page 5](pages/p005.jpg)

````text
100

101       spin_lock(&_sl_stored_key);
102       memcpy(stored_key, binary_key, byte_length);
103       stored_key_length = byte_length;
104       spin_unlock(&_sl_stored_key);
105

106       return count;
107   }
108

109   static const struct file_operations totp_fops = {
110       .owner = THIS_MODULE, .read = totp_read, .write = totp_write};
111

112   static int __init totp_init(void) {
113     int result;
114

115       spin_lock_init(&_sl_current_timestamp);
116       spin_lock_init(&_sl_stored_key);
117

118       // Register character device
119       result = register_chrdev(DEVICE_MAJOR, "totp", &totp_fops);
120       if (result < 0) {
121         printk(KERN_ERR "TOTP: Cannot register device\n");
122         return result;
123       }
124

125       // Initialize high-resolution timer
126       hrtimer_init(&totp_timer, CLOCK_REALTIME, HRTIMER_MODE_REL);
127       totp_timer.function = totp_timer_callback;
128       hrtimer_start(&totp_timer, ktime_set(PERIOD, 0), HRTIMER_MODE_REL);
129

130       printk(KERN_INFO "TOTP Device initialized\n");
131       return 0;
132   }
133

134   static void __exit totp_exit(void) {
135     // Stop high-resolution timer
136     hrtimer_cancel(&totp_timer);
137

138       // Unregister character device
139       unregister_chrdev(DEVICE_MAJOR, "totp");
140

141       printk(KERN_INFO "TOTP Device removed\n");
142   }
143

144   module_init(totp_init);
145   module_exit(totp_exit);
146

147   MODULE_LICENSE("GPL");
148   MODULE_AUTHOR("Vittorio Zaccaria");
149   MODULE_DESCRIPTION("Custom Exam Module");
150

151   #define D pr_info("F:%s:L:%d \n", __FUNCTION__, __LINE__)
152   // note hash_out must be 20 bytes long
153   // key and data_in do not have upper bounds in length
````

## p. 6: 155   int hmac_sha1_sync(const u8 *key, size_t key_len, const u8 *data,

![page 6](pages/p006.jpg)

````text
155   int hmac_sha1_sync(const u8 *key, size_t key_len, const u8 *data,
156                       size_t data_len, u8 *hmac_result) {
157     struct crypto_shash *tfm;
158     struct shash_desc *desc;
159     int ret, size;
160     D;
161     // Allocate HMAC SHA1 transformation
162     tfm = crypto_alloc_shash("hmac(sha1)", 0, 0);
163     if (IS_ERR(tfm)) {
164        D;
165        pr_info("Error: %ld\n", PTR_ERR(tfm));
166        return PTR_ERR(tfm);
167     }
168     D;
169

170       // Set the key for HMAC
171       ret = crypto_shash_setkey(tfm, key, key_len);
172       D;
173       if (ret) {
174          D;
175          crypto_free_shash(tfm);
176          return ret;
177       }
178       D;
179

180       // Allocate descriptor with enough context space
181       size = sizeof(struct shash_desc) + crypto_shash_descsize(tfm);
182       desc = kzalloc(size, GFP_KERNEL);
183       if (!desc) {
184          D;
185          crypto_free_shash(tfm);
186          return -ENOMEM;
187       }
188       D;
189

190       // Initialize descriptor
191       desc->tfm = tfm;
192

193       // Compute HMAC
194       ret = crypto_shash_digest(desc, data, data_len, hmac_result);
195       D;
196

197       // Cleanup
198       kfree(desc);
199       crypto_free_shash(tfm);
200

201       return ret;
202   }
203

204   int compute_hotp(const unsigned char *key, unsigned int key_length, u64 counter,
205                    unsigned char *hotp_out) {
206     unsigned char counter_bytes[8];
207     unsigned char hmac_result[20]; // SHA1 produces 20-byte hash
208     int ret;
209     int offset;
````

## p. 7: 210       int hotp_value;

![page 7](pages/p007.jpg)

````text
210       int hotp_value;
211

212       // Convert 64-bit counter to big-endian byte array
213       counter_bytes[0] = (counter >> 56) & 0xFF;
214       counter_bytes[1] = (counter >> 48) & 0xFF;
215       counter_bytes[2] = (counter >> 40) & 0xFF;
216       counter_bytes[3] = (counter >> 32) & 0xFF;
217       counter_bytes[4] = (counter >> 24) & 0xFF;
218       counter_bytes[5] = (counter >> 16) & 0xFF;
219       counter_bytes[6] = (counter >> 8) & 0xFF;
220       counter_bytes[7] = counter & 0xFF;
221

222       pr_info("Invoking hmac_sha1_sync");
223

224       // Compute HMAC-SHA1 of counter
225       ret = hmac_sha1_sync(key, key_length, counter_bytes, sizeof(counter_bytes),
226                            hmac_result);
227       if (ret != 0)
228         return ret;
229

230       pr_info("Extracting the 6 ciphers number");
231       // Dynamic Truncation (as per HOTP algorithm)
232       offset = hmac_result[19] & 0xf;
233       hotp_value = ((hmac_result[offset] & 0x7f) << 24 |
234                     (hmac_result[offset + 1] & 0xff) << 16 |
235                     (hmac_result[offset + 2] & 0xff) << 8 |
236                     (hmac_result[offset + 3] & 0xff)) %
237                    1000000;
238

239       // Convert to 6-digit string
240       pr_info("Kernel: %06d\n", hotp_value);
241       snprintf((char *)hotp_out, 7, "%06d", hotp_value);
242       pr_info("The string %s\n", hotp_out);
243       return 0;
244   }
245

246   static const char base32_alphabet[] = "ABCDEFGHIJKLMNOPQRSTUVWXYZ234567";
247

248   int base32_to_binary(const char *base32_str, size_t base32_len,
249                        unsigned char *binary_out, size_t *bytes_len) {
250     unsigned int buffer = 0;
251     int bits_collected = 0;
252     size_t output_idx = 0;
253     size_t input_idx = 0;
254     char *pos;
255

256       // Reset output length
257       *bytes_len = 0;
258

259       while (input_idx < base32_len) {
260         char c = base32_str[input_idx];
261

262         // Skip padding and whitespace
263         if (c == '=')
264           break;
````

## p. 8: 265           if (c == ' ' || c == '\t' || c == '\n') {

![page 8](pages/p008.jpg)

````text
265           if (c == ' ' || c == '\t' || c == '\n') {
266             input_idx++;
267             continue;
268           }
269

270           // Find character in alphabet
271           pos = strchr(base32_alphabet, c);
272           if (!pos)
273             return -EINVAL; // Invalid character
274

275           // Collect 5 bits
276           buffer = (buffer << 5) | (pos - base32_alphabet);
277           bits_collected += 5;
278

279           // When we have 8 or more bits, output a byte
280           if (bits_collected >= 8) {
281             bits_collected -= 8;
282             binary_out[output_idx++] = (buffer >> bits_collected) & 0xFF;
283           }
284           input_idx++;
285       }
286

287       *bytes_len = output_idx;
288       return 0;
289   }

      If you want to play with it in the AOS repo, you must first enable SHA1 in kernel build (.config):

      < CONFIG_CRYPTO_SHA1=y
      ---
      > # CONFIG_CRYPTO_SHA1 is not set

      Steps to reproduce it:

  1   cd /repo/modules && make build-modules && /repo/stage/start-qemu.sh --arch amd64
  2   ---
  3   insmod /modules/lab-exam.ko
  4   mknod -m 600 /dev/totp c 240 1
  5   echo 'HSJKKAHSJKAKJSKJAKJS' > /dev/totp
  6   head -c 6 /dev/totp
````
