# UKLsoal7[UKL7.java](https://github.com/user-attachments/files/23922832/UKL7.java)
/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 */

package com.mycompany.ukl7;

import java.util.ArrayList;
import java.util.Scanner;

public class UKL7 {
    
    static class Cookie {
        String nama;
        int hargaProduksi;
        int hargaJual;
        int jumlahTerjual;
        int totalBiaya;
        int totalPendapatan;
        int labaRugi;
        String status;

        public Cookie(String nama, int hargaProduksi, int hargaJual, int jumlahTerjual) {
            this.nama = nama;
            this.hargaProduksi = hargaProduksi;
            this.hargaJual = hargaJual;
            this.jumlahTerjual = jumlahTerjual;
            
            
            this.totalBiaya = hargaProduksi * jumlahTerjual;
            this.totalPendapatan = hargaJual * jumlahTerjual;
            this.labaRugi = totalPendapatan - totalBiaya;
            
            
            if (labaRugi > 0) {
                this.status = "Laba";
            } else if (labaRugi < 0) {
                this.status = "Rugi";
            } else {
                this.status = "Impas";
            }
        }
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        ArrayList<Cookie> daftarCookies = new ArrayList<>();
        
        System.out.print("Masukkan jumlah jenis cookies(berapa?): ");
        int jumlahJenis = scanner.nextInt();
        scanner.nextLine(); 
        
        
        for (int i = 1; i <= jumlahJenis; i++) {
            System.out.println("\nCookies ke-" + i + ":");
            System.out.print("Nama cookies(apa?): ");
            String nama = scanner.nextLine();
            
            System.out.print("Harga produksi per bungkus(berapa): ");
            int hargaProduksi = scanner.nextInt();
            
            System.out.print("Harga jual per bungkus(berapa): ");
            int hargaJual = scanner.nextInt();
            
            System.out.print("Jumlah terjual(berapa?): ");
            int jumlahTerjual = scanner.nextInt();
            scanner.nextLine(); 
            
            
            Cookie cookie = new Cookie(nama, hargaProduksi, hargaJual, jumlahTerjual);
            daftarCookies.add(cookie);
        }
        
       
        System.out.println("\n" + "-".repeat(80));
        System.out.printf("%-20s | %-15s | %-15s | %-10s | %-6s%n", 
                          "Nama Cookies", "Total Biaya", "Total Pendapatan", "Laba/Rugi", "Status");
        System.out.println("-".repeat(80));
        
        
        int totalLabaRugi = 0;
        Cookie cookiesLabaTertinggi = null;
        int labaTertinggi = Integer.MIN_VALUE;
        
        
        for (Cookie c : daftarCookies) {
            System.out.printf("%-20s | Rp%-14d | Rp%-14d | Rp%-9d | %-6s%n",
                              c.nama, c.totalBiaya, c.totalPendapatan, c.labaRugi, c.status);
            
            totalLabaRugi += c.labaRugi;
            
            
            if (c.labaRugi > 0 && c.labaRugi > labaTertinggi) {
                labaTertinggi = c.labaRugi;
                cookiesLabaTertinggi = c;
            }
        }
        
        System.out.println("-".repeat(80));
        System.out.printf("Total Laba/Rugi Keseluruhan: Rp%d%n", totalLabaRugi);
        
        
        if (cookiesLabaTertinggi != null) {
            System.out.printf("Cookies dengan Laba Tertinggi: %s (Rp%d)%n", 
                              cookiesLabaTertinggi.nama, cookiesLabaTertinggi.labaRugi);
        } else {
            System.out.println("Tidak ada cookies yang menghasilkan laba.");
        }
        
        
    }
}
