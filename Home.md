#include <unistd.h>

void	ft_print_alphabet(void)
{
	char	a;

	a = 'a';
	while (a <= 'z')
	{
		write(1, &a, 1);
		a = a + 1;
	}
}

int	main(void)
{
	ft_print_alphabet();
}

#include <unistd.h>

void	ft_print_reverse_alphabet(void)
{
	char	a;

	a = 'z';
	while (a >= 'a')
	{
		write(1, &a, 1);
		a = a - 1;
	}
}

int	main(void)
{
ft_print_reverse_alphabet();
}

#include <unistd.h>

void	ft_print_numbers(void)
{
	char	a;

	a = '0';
	while (a <= '9')
	{
		write(1, &a, 1);
		a++;
	}
}

int	main(void)
{
	ft_print_numbers();
}


#include <unistd.h>

void	ft_is_negative(int n)
{
	if (n >= 0)
	{
		write (1, "P", 1);
	}
	else
	{
		write (1, "N", 1);
	}
}

int	main(void)
{
	int x;

	x = 1;
	ft_is_negative(x);
}


#include <unistd.h>

void	val_ft(char a, char b, char c)
{
	if ((a == '7') && (b == '8') && (c == '9'))
	{
		write (1, &a, 1);
		write (1, &b, 1);
		write (1, &c, 1);
	}
	else
	{
		write (1, &a, 1);
		write (1, &b, 1);
		write (1, &c, 1);
		write (1, ", ", 2);
	}
}

void	ft_print_comb(void)
{
	char	a;
	char	b;
	char	c;

	a = '0';
	while (a <= '7')
	{
		b = a + 1;
		while (b <= '8')
		{
			c = b + 1;
			while (c <= '9')
			{
				val_ft(a, b, c);
				c++;
			}
			b++;
		}
		a++;
	}
}

int	main(void)
{
	ft_print_comb();
}


#include <unistd.h>

void	ft_putchar(char c)
{
	write(1, &c, 1);
}

void	print_two_digit_number(int number)
{
	if (number < 10)
	{
		ft_putchar('0');
		ft_putchar(number + '0');
	}
	else
	{
		ft_putchar(number / 10 + '0');
		ft_putchar(number % 10 + '0');
	}
}

void	print_two_numbers(int first, int second)
{
	print_two_digit_number(first);
	ft_putchar(' ');
	print_two_digit_number(second);
	if (first != 98 || second != 99)
	{
		ft_putchar(',');
		ft_putchar(' ');
	}
}

void	ft_print_comb2(void)
{
	int	first;
	int	second;

	first = 0;
	second = 0;
	while (first <= 99)
	{
		second = first + 1;
		while (second <= 99)
		{
			print_two_numbers(first, second);
			second++;
		}
		first++;
	}
}

int	main(void)
{
	ft_print_comb2();
}


#include <unistd.h>

void	ft_abcdario(char x)
{
	char	y;

	x = 97;
	while (x <= 122)
	{
		if (x % 2 == 0)
		{
			y = x - 32;
			write(1, &y, 1);
		}
		else
		{
			write(1, &x, 1);
		}
		x++;
	}
	write(1, "\n", 1);
}

int	main(void)
{
	char c;

	ft_abcdario(c);
}
