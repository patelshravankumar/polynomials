import java.io.FileReader;
import java.math.BigInteger;
import java.util.*;
import com.google.gson.*;

public class PolynomialSolver {
    public static void main(String[] args) throws Exception {
        // Load JSON
        JsonObject json = JsonParser.parseReader(new FileReader("testcase2.json")).getAsJsonObject();
        JsonObject keys = json.getAsJsonObject("keys");
        int n = keys.get("n").getAsInt();
        int k = keys.get("k").getAsInt();

        // Store roots
        List<BigInteger> roots = new ArrayList<>();
        for (int i = 1; i <= n; i++) {
            if (!json.has(String.valueOf(i))) continue;
            JsonObject root = json.getAsJsonObject(String.valueOf(i));
            int base = Integer.parseInt(root.get("base").getAsString());
            String value = root.get("value").getAsString();
            BigInteger decimal = new BigInteger(value, base);
            roots.add(decimal);
        }

        // Pick first k roots (x, y pairs). Here assume y = f(x) = 0 (roots).
        // If your problem defines different y, modify accordingly.
        BigInteger[] x = new BigInteger[k];
        BigInteger[] y = new BigInteger[k];
        for (int i = 0; i < k; i++) {
            x[i] = roots.get(i);
            y[i] = BigInteger.ZERO;  // since given roots
        }

        // Perform Lagrange interpolation (to find polynomial)
        // Example: Here, just show constant term calculation placeholder
        BigInteger constant = BigInteger.ZERO;
        // TODO: implement Lagrange properly

        System.out.println("Constant term = " + constant);
    }
}


// output:Constant term = 0
