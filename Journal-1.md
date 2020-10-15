Base/Radix: The number of different digits, or the combination of digits and letters, that a counting system uses to represent numbers.

To build a number system, once you have used all of your symbols, you add up another digit to the left and then make your right number 0. Each time you have to revert the number on the right back to 0, you increase the number on the left by 1, until the number on the left has reached its maximum value, at which point you make another new number to the left and make both the right and middle digits zero. This process is called positional notation and it can be repeated for as many digits as you like. When you think about it, the standard system of counting is a number system in its own right. Because after 9, you make turn that 9 into a 0, and increment the digit to the left instead.

Binary is the number system with the smallest base, at a base of 2, and therefore it takes up the most space. Computers like to use binary to store data, but the hexadecimal format is also very common. The hexadecimal number system is an alphanumeric number system, one that uses both characters and digits to represent a number. The hexadecimal number system uses the digits 0 through 9 and the characters A through F, which altogether contains 16 different values. A single hexadecimal digit can be represented by 4 binary digits. Java and C use 0x to represent hexadecimal numbers, but since hexadecimal numbers are not case-sensitive, 0X can be used as well.

Word: A unit of data with a defined bit length that a CPU (central processing unit) can process in one go.

Least significant bit: The leftmost bit in a word.


Most significant bit/Sign bit: The rightmost bit in a word.

With 32 bits, we have 2³² bit patterns which means we can represent numbers from 0 to 2³²-1 (4,294,967,295). Many computers have shifted from using 32 bit word sizes to using 64 bit word sizes in recent years. To represent negative values, most computers use two’s complement encoding. With this encoding, the most significant bit is a single digit which is marked as either a 0 for a positive number or a 1 for a negative number.

To convert an unsigned number with w-bits to a number with more than w bits, we simply add 0s to the left. For example, if we wanted to convert a 16-bit unsigned number into a 32-bit number, we would add 16 more bits and make them all 0s. This is called zero extension. To convert a two’s complement number with w bits, to a word which has more than w bits, we can use sign extension. Sign extension is done by inverting every 0 to a 1 and every 1 to a 0, and then adding one to the result.