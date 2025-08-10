# calculator
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;

public class CalculatorGUI extends JFrame implements ActionListener {
    JTextField tf1, tf2, tfResult;
    JButton add, sub, mul, div;

    public CalculatorGUI() {
        setTitle("Calculator");
        setSize(300, 200);
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setLayout(new GridLayout(5, 2, 5, 5));

        tf1 = new JTextField();
        tf2 = new JTextField();
        tfResult = new JTextField();
        tfResult.setEditable(false);

        add(new JLabel("First Number:"));
        add(tf1);
        add(new JLabel("Second Number:"));
        add(tf2);

        add = new JButton("+");
        sub = new JButton("-");
        mul = new JButton("*");
        div = new JButton("/");

        add(add);
        add(sub);
        add(mul);
        add(div);

        add(new JLabel("Result:"));
        add(tfResult);

        add.addActionListener(this);
        sub.addActionListener(this);
        mul.addActionListener(this);
        div.addActionListener(this);

        setVisible(true);
    }

    public void actionPerformed(ActionEvent e) {
        try {
            double num1 = Double.parseDouble(tf1.getText());
            double num2 = Double.parseDouble(tf2.getText());
            double result = 0;

            if (e.getSource() == add) {
                result = num1 + num2;
            } else if (e.getSource() == sub) {
                result = num1 - num2;
            } else if (e.getSource() == mul) {
                result = num1 * num2;
            } else if (e.getSource() == div) {
                if (num2 == 0) {
                    tfResult.setText("Error: Divide by zero");
                    return;
                }
                result = num1 / num2;
            }
            tfResult.setText(String.valueOf(result));
        } catch (NumberFormatException ex) {
            tfResult.setText("Invalid input");
        }
    }

    public static void main(String[] args) {
        new CalculatorGUI();
    }
}
