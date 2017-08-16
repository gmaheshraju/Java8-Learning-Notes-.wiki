Welcome to the Java8-Learning-Notes- wiki!

Look at the code below(Student is a Java Class which has name,score,gradYear Fields and Paramaterized constructor)

Logic to find highest score  of a student who graduated in the year 2013.

            List<Student> studentObj = new ArrayList<Student>();

		studentObj.add(new Student("Mahesh", "2013", 71.0));

		studentObj.add(new Student("Hansini", "2013", 89.0));

		studentObj.add(new Student("Rajesh", "2013", 91.0));

		double highestScore = 0.0;
		for (Student s : studentObj) {

			if ("2013".equals(s.getGradYear())) {
				if (s.getScore() > highestScore) {
					highestScore = s.getScore();
				}

			}
		}
