Public static void main(string[]args) {
    RegularPolygon P1 = new RegularPolygon();
    RegularPolygon P2 = new RegularPolygon(6, 4);
    RegularPolygon P3 = new RegularPolygon(10, 4, 5.6, 7.8);

    PrintPolygon("Polygon 1", p1);
    PrintPolygon("Polygon 2", p2);
    PrintPolygon("Polygon 3", p3);

Private static void print polygon(string label, regular polygon p)
    System.out.println(label);
    System.out.println("Perimeter;.2f%n, p.get perimeter())
    System.out.println("Area:%.2f%n%n", p.getArea());
    