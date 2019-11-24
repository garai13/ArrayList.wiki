**ArrayList** - автоматически расширяемый массив. Мы можем работать с массивом, но при этом не используются квадратные скобки. 

**ArrayList**  создается:

ArrayList cats = new ArrayList();

Размер ArrayList **не указывается**, поскольку он является автоматически расширяемым.

add() - метод для добавления нового элемента.

indexOf() - метод для нахождения индекса в объекте.

get() - метод для поиска элемента по индексу.

contains() - метод для проверки ArrayList на содержание какого- либо объекта.Метод проверяет содержится ли элемент во внутреннем массиве ArrayList’a, и возвращает результат в виде boolean — true или false.

clear() - для очистки списка.

в отличие от массивов, в ArrayList метод toString() переопределен и сразу выводит список в формате строки.

toArray() - метод для получения массива из объекта.

size() - метод чтобы узнать размер списка.

Метод **add():**

public static void main(String[] args) {

   ArrayList cats = new ArrayList();

   cats.add(new Cat("Бегемот"));
}

Метод **indexOf():**

public static void main(String[] args) {

   ArrayList<Cat> cats = new ArrayList<>();

   Cat thomas = new Cat("Томас");

Cat behemoth = new Cat("Бегемот");

   Cat philipp = new Cat("Филипп Маркович");

Cat pushok = new Cat("Пушок");

   cats.add(thomas); 

cats.add(behemoth);

   cats.add(philipp);

   cats.add(pushok);

   int thomasIndex = cats.indexOf(thomas);

   System.out.println(thomasIndex);
}

Метод **get():**

public static void main(String[] args) {

   ArrayList<Cat> cats = new ArrayList<>();

   Cat thomas = new Cat("Томас");

   Cat behemoth = new Cat("Бегемот");

   Cat philipp = new Cat("Филипп Маркович");

   Cat pushok = new Cat("Пушок");

   cats.add(thomas);

   cats.add(behemoth);

   cats.add(philipp);

   cats.add(pushok);

   Cat secondCat = cats.get(1);

   System.out.println(secondCat);
}
 Метод **contains():**

public static void main(String[] args) {

   ArrayList<Cat> cats = new ArrayList<>();

   Cat thomas = new Cat("Томас");

   Cat behemoth = new Cat("Бегемот");

   Cat philipp = new Cat("Филипп Маркович");

   Cat pushok = new Cat("Пушок");

   cats.add(thomas);

   cats.add(behemoth);

   cats.add(philipp);

   cats.add(pushok);

   cats.remove(pushok);

   System.out.println(cats.contains(pushok));

}

ArrayList позволяет вставлять данные не только в конец массива, но и в любую ячейку по индексу.

Для этого у него есть два метода:

add(int index, Cat element)

set(int index, Cat element)

add() сначала сдвигает все элементы начиная с [index] к концу массива, а в образовавшуюся пустую ячейку добавляет нужный тебе объект.

через set() затирает старое значение, хранящееся в ячейке.

Метод **clear():**

public static void main(String[] args) {

   ArrayList<Cat> cats = new ArrayList<>();

   Cat thomas = new Cat("Томас");

   Cat behemoth = new Cat("Бегемот");

   Cat philipp = new Cat("Филипп Маркович");

   Cat pushok = new Cat("Пушок");

   cats.add(thomas);

   cats.add(behemoth);

   cats.add(philipp);

   cats.add(pushok);

   cats.clear();

   System.out.println(cats.toString());

}

метод **toArray():**

public static void main(String[] args) {

   ArrayList<Cat> cats = new ArrayList<>();

   Cat thomas = new Cat("Томас");

   Cat behemoth = new Cat("Бегемот");

   Cat philipp = new Cat("Филипп Маркович");

   Cat pushok = new Cat("Пушок");

   cats.add(thomas);

   cats.add(behemoth);

   cats.add(philipp);

   cats.add(pushok);

   Cat[] catsArray = cats.toArray(new Cat[0]);

   System.out.println(Arrays.toString(catsArray));

}

метода **size():**

public static void main(String[] args) {

   ArrayList<Cat> cats = new ArrayList<>();


   Cat thomas = new Cat("Томас");

   Cat behemoth = new Cat("Бегемот");

   Cat philipp = new Cat("Филипп Маркович");

   Cat pushok = new Cat("Пушок");

   cats.add(thomas);

   cats.add(behemoth);

   cats.add(philipp);

   cats.add(pushok);

   System.out.println(cats.size());

}

 У ArrayList есть соответствующий **конструктор**. Но его поведение в плане добавления новых элементов от этого не изменится:

public static void main(String[] args) {

   ArrayList<Cat> cats = new ArrayList<>(2);//создаем ArrayList с изначальной вместимостью 2


   Cat thomas = new Cat("Томас");

   Cat behemoth = new Cat("Бегемот");

   Cat philipp = new Cat("Филипп Маркович");

   Cat pushok = new Cat("Пушок");

   cats.add(thomas);

   cats.add(behemoth);

   cats.add(philipp);

   cats.add(pushok);

   System.out.println(cats.size());

}
