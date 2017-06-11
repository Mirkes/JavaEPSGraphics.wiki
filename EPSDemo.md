     package epsdemo;
     
     import epsgraph.MyEPSGraphics;
     
     import java.awt.BorderLayout;
     import java.awt.Color;
     import java.awt.Container;
     import java.awt.Dimension;
     import java.awt.Graphics;
     import java.awt.GridBagConstraints;
     import java.awt.GridBagLayout;
     import java.awt.Insets;
     import java.awt.Toolkit;
     import java.awt.event.ActionEvent;
     import java.awt.event.ActionListener;
     
     import java.awt.image.BufferedImage;
     
     import java.io.BufferedWriter;
     
     import java.io.File;
     import java.io.FileWriter;
     
     import java.io.IOException;
     
     import java.util.Random;
     
     import javax.imageio.ImageIO;
     
     import javax.sound.sampled.Line;
     
     import javax.swing.BorderFactory;
     import javax.swing.Box;
     import javax.swing.BoxLayout;
     import javax.swing.JButton;
     import javax.swing.JCheckBox;
     import javax.swing.JFileChooser;
     import javax.swing.JFrame;
     import javax.swing.JLabel;
     import javax.swing.JMenu;
     import javax.swing.JMenuBar;
     import javax.swing.JMenuItem;
     import javax.swing.JOptionPane;
     import javax.swing.JPanel;
     import javax.swing.UIManager;
     
     
     public class EpsDemo extends JFrame {
         @SuppressWarnings("compatibility:-383997016718499079")
         private static final long serialVersionUID = 6721900896500448730L;
     
         // Components
         private final JPanel draw = new JPanel(null);
         private final JCheckBox debug = new JCheckBox("Debug", false);
         private final JCheckBox encapsFont = new JCheckBox("Encapsulate Fonts", false);
         static Random rnd = new Random();
         private final static int XSIZE = 300;
         private final static int YSIZE = 300;
         JFileChooser fc = new JFileChooser();
     
         public EpsDemo() {
             try {
                 jbInit();
             } catch (Exception e) {
                 e.printStackTrace();
             }
             Dimension screenSize = Toolkit.getDefaultToolkit().getScreenSize();
             Dimension frameSize = this.getSize();
             if (frameSize.height > screenSize.height) {
                 frameSize.height = screenSize.height;
             }
             if (frameSize.width > screenSize.width) {
                 frameSize.width = screenSize.width;
             }
             this.setLocation((screenSize.width - frameSize.width) / 2, (screenSize.height - frameSize.height) / 2);
             this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
             this.setVisible(true);
         }
     
         public static void main(String[] args) {
             try {
                 UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
             } catch (Exception e) {
                 e.printStackTrace();
             }
             new EpsDemo();
         }
     
         private void jbInit() throws Exception {
             JMenuBar menuBar = new JMenuBar();
             this.setJMenuBar(menuBar);
             Container cont = this.getContentPane();
             draw.setMinimumSize(new Dimension(XSIZE * 2, YSIZE * 2));
             draw.setSize(new Dimension(XSIZE * 2, YSIZE * 2));
             draw.setPreferredSize(new Dimension(XSIZE * 2, YSIZE * 2));
             this.setTitle("EPS Demo");
     
             // Create menu
             JMenu menu = new JMenu("File");
             JMenuItem mi = new JMenuItem("Exit");
             mi.addActionListener(new ActionListener() {
                 public void actionPerformed(ActionEvent ae) {
                     fileExit_ActionPerformed(ae);
                 }
             });
             menu.add(mi);
             menuBar.add(menu);
     
             menu = new JMenu("Help");
             mi = new JMenuItem("About");
             mi.addActionListener(new ActionListener() {
                 public void actionPerformed(ActionEvent ae) {
                     helpAbout_ActionPerformed(ae);
                 }
             });
             menu.add(mi);
             menuBar.add(menu);
     
             // Create main form
             JPanel pan = new JPanel();
             pan.setLayout(new BoxLayout(pan, BoxLayout.Y_AXIS));
             // Add buttons to draw
             JButton b = new JButton("Oval draw");
             b.addActionListener(new ActionListener() {
                 public void actionPerformed(ActionEvent ae) {
                     addFigure(new OvalDraw());
                 }
             });
             b.setAlignmentX(0.5f);
             pan.add(b);
             b = new JButton("Oval fill");
             b.addActionListener(new ActionListener() {
                 public void actionPerformed(ActionEvent ae) {
                     addFigure(new OvalFill());
                 }
             });
             b.setAlignmentX(0.5f);
             pan.add(b);
             b = new JButton("Rectangular draw");
             b.addActionListener(new ActionListener() {
                 public void actionPerformed(ActionEvent ae) {
                     addFigure(new RectDraw());
                 }
             });
             b.setAlignmentX(0.5f);
             pan.add(b);
             b = new JButton("Rectangular fill");
             b.addActionListener(new ActionListener() {
                 public void actionPerformed(ActionEvent ae) {
                     addFigure(new RectFill());
                 }
             });
             b.setAlignmentX(0.5f);
             pan.add(b);
             b = new JButton("Line draw");
             b.addActionListener(new ActionListener() {
                 public void actionPerformed(ActionEvent ae) {
                     addFigure(new Line());
                 }
             });
             b.setAlignmentX(0.5f);
             pan.add(b);
             b = new JButton("Clear");
             b.addActionListener(new ActionListener() {
                 public void actionPerformed(ActionEvent ae) {
                     draw.removeAll();
                     draw.repaint();
                 }
             });
             b.setAlignmentX(0.5f);
             pan.add(b);
             pan.add(Box.createVerticalGlue());
     
             // Add option
             debug.setAlignmentX(0.5f);
             pan.add(debug);
             encapsFont.setAlignmentX(0.5f);
             pan.add(encapsFont);
             pan.add(Box.createVerticalGlue());
     
             // The last button to write file
             b = new JButton("Save file");
             b.addActionListener(new ActionListener() {
                 public void actionPerformed(ActionEvent ae) {
                     if (fc.showSaveDialog(null) != JFileChooser.APPROVE_OPTION)
                         return;
                     String fileName = fc.getSelectedFile().getPath();
                         try {
                             MyEPSGraphics mg = new MyEPSGraphics(draw.getWidth(), draw.getHeight(), "EPS Demo", //
                             "EM Mirkes, University of Leicester", new BufferedWriter(new FileWriter(fileName+".eps")));
                             mg.setDebug(debug.isSelected());
                             mg.encapsulateFonts(encapsFont.isSelected());
                             draw.paint(mg);
                             mg.close();
                             // Write png file for comparison
                             BufferedImage image =
                                 new BufferedImage(draw.getWidth(), draw.getHeight(), BufferedImage.TYPE_INT_RGB);
                             draw.paint(image.getGraphics());
                             ImageIO.write(image, "png", new File(fileName+".png"));
                         } catch (IOException e) {
                             e.printStackTrace();
                         }
                 }
             });
             b.setAlignmentX(0.5f);
             pan.add(b);
     
             // Final forming of screen
             cont.setLayout(new BorderLayout());
             cont.add(pan, BorderLayout.WEST);
             cont.add(draw, BorderLayout.CENTER);
             draw.setBackground(Color.WHITE);
             //Set size
             pack();
         }
     
         void fileExit_ActionPerformed(ActionEvent e) {
             System.exit(0);
         }
     
         void helpAbout_ActionPerformed(ActionEvent e) {
             JOptionPane.showMessageDialog(this, new AboutPanel(), "About", JOptionPane.PLAIN_MESSAGE);
         }
     
         void addFigure(Figure fig) {
             draw.add(fig, 0);
             fig.setLocation(fig.xx, fig.yy);
             draw.revalidate();
             draw.repaint();
         }
     
         private static class AboutPanel extends JPanel {
             @SuppressWarnings("compatibility:-3821978978706994725")
             private static final long serialVersionUID = -8574759773170005099L;
     
             AboutPanel() {
                 this.setLayout(new GridBagLayout());
                 this.setBorder(BorderFactory.createEtchedBorder());
                 this.add(new JLabel("Title: EPS Demo"),
                          new GridBagConstraints(0, 0, 1, 1, 0.0, 0.0, GridBagConstraints.WEST, GridBagConstraints.NONE,
                                                 new Insets(5, 15, 0, 15), 0, 0));
                 this.add(new JLabel("Author: Evgeny M Mirkes"),
                          new GridBagConstraints(0, 1, 1, 1, 0.0, 0.0, GridBagConstraints.WEST, GridBagConstraints.NONE,
                                                 new Insets(0, 15, 0, 15), 0, 0));
                 this.add(new JLabel("Licence: GNU GPL 3"),
                          new GridBagConstraints(0, 2, 1, 1, 0.0, 0.0, GridBagConstraints.WEST, GridBagConstraints.NONE,
                                                 new Insets(0, 15, 0, 15), 0, 0));
                 this.add(new JLabel("Institution: University of Leicester"),
                          new GridBagConstraints(0, 3, 1, 1, 0.0, 0.0, GridBagConstraints.WEST, GridBagConstraints.NONE,
                                                 new Insets(0, 15, 5, 15), 0, 0));
                 this.add(new JLabel("This softvare demonstrate usage of epsgraph package"),
                          new GridBagConstraints(0, 4, 1, 1, 0.0, 0.0, GridBagConstraints.WEST, GridBagConstraints.NONE,
                                                 new Insets(0, 15, 5, 15), 0, 0));
             }
         }
     
         private static class Figure extends JPanel {
             @SuppressWarnings("compatibility:5952488911738322984")
             private static final long serialVersionUID = -3200309165284012789L;
     
             protected String name = "";
             protected final Color col;
             protected final int xx, yy, w, h;
     
             Figure() {
                 // Generate color
                 col = new Color(rnd.nextFloat(), rnd.nextFloat(), rnd.nextFloat());
                 // Generate coordinates and sizes
                 xx = rnd.nextInt(XSIZE);
                 yy = rnd.nextInt(YSIZE);
                 w = rnd.nextInt(XSIZE) + 20;
                 h = rnd.nextInt(YSIZE) + 20;
                 setSize(w, h);
                 setOpaque(false);
             }
     
             public void paint(Graphics g) {
                 super.paint(g);
                 draw(g);
                 g.setColor(Color.BLACK);
                 g.drawString(name, 0, 10);
             }
     
             protected void draw(Graphics g) {
             }
         }
     
         private static class Line extends Figure {
             @SuppressWarnings("compatibility:6027513635747324985")
             private static final long serialVersionUID = -2304942519186488823L;
     
             Line() {
                 super();
                 name = "Line";
             }
     
             protected void draw(Graphics g) {
                 g.setColor(col);
                 g.drawLine(0, 0, w, h);
             }
         }
     
         private static class RectDraw extends Figure {
             @SuppressWarnings("compatibility:-8788331492420158631")
             private static final long serialVersionUID = -2304942519186488823L;
     
             RectDraw() {
                 name = "Rect draw";
             }
     
             protected void draw(Graphics g) {
                 g.setColor(col);
                 g.drawRect(0, 0, w - 1, h - 1);
             }
         }
     
         private static class RectFill extends Figure {
             @SuppressWarnings("compatibility:3849162363717529936")
             private static final long serialVersionUID = -2304942519186488823L;
     
             RectFill() {
                 name = "Rect fill";
             }
     
             protected void draw(Graphics g) {
                 g.setColor(col);
                 g.fillRect(0, 0, w, h);
             }
         }
     
         private static class OvalDraw extends Figure {
             @SuppressWarnings("compatibility:410947853559132154")
             private static final long serialVersionUID = -2304942519186488823L;
     
             OvalDraw() {
                 name = "Oval draw";
             }
     
             protected void draw(Graphics g) {
                 g.setColor(col);
                 g.drawOval(0, 0, w, h);
             }
         }
     
         private static class OvalFill extends Figure {
             @SuppressWarnings("compatibility:-2921639680414782370")
             private static final long serialVersionUID = -2304942519186488823L;
     
             OvalFill() {
                 name = "Oval fill";
             }
     
             protected void draw(Graphics g) {
                 g.setColor(col);
                 g.fillOval(0, 0, w, h);
             }
         }
     }

