Console.WriteLine("Это мой первый проект");

Console.WriteLine("Надеюсь вы не будете судить его строго");
            Console.WriteLine("Начнём проект");
            int age;
string name;
string sex;
Console.WriteLine("Введите возраст");
            age = Convert.ToInt32(Console.ReadLine());
            if (age > 16 || age == 16)
                Console.WriteLine("Сответcвует моему возрасту для начинающего программиста");
            else if (age< 16 || age != 16)
                Console.WriteLine("не соответствует ");

            Console.WriteLine("Введите моё имя");
            name = Convert.ToString(Console.ReadLine());
            if (name == "danil") 
            Console.WriteLine("Это так :)");

            else
            Console.WriteLine("Тогда нет");

            Console.WriteLine("Введите мой пол");
sex = Convert.ToString(Console.ReadLine());
if (sex == "man" && sex != "girl")
                Console.WriteLine("я мужского пола");
            else if (sex == "girl" || sex != "man")
                Console.WriteLine("я не мужского пола");

            string city;

Console.WriteLine("Какой у тебя город?");
            city = Convert.ToString(Console.ReadLine());

            Console.WriteLine("\n И так, у тебя " + sex + " пол, тебя зовут " + name + ", тебе " + age + " лет");